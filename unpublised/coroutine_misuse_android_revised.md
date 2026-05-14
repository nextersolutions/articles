# You're Spawning Too Many Coroutines (And Your App Is Paying the Price)

*A love letter to Kotlin coroutines - and a gentle intervention*

---

We need to talk.

I've seen it in code reviews. I've seen it in open-source projects. I've seen it in my own commits at 2 AM when I was "just making it work." We Android developers have a deeply unhealthy relationship with `viewModelScope.launch {}`.

Coroutines are incredible. They made async Android development feel human again. But somewhere along the way, we started wrapping **everything** in a coroutine - like a developer who just discovered `sealed class` and suddenly every data model needs seventeen subclasses.

Let's talk about the actual problems this causes, why they hurt, and how to fix them.

---

## First, Let's Kill a Myth

You may have heard that unnecessary coroutines "pile up" or "leak" or "create zombies." That's mostly folklore. A coroutine launched in `viewModelScope` that finishes its work returns immediately - its `Job` is removed from the parent's children list, and the GC reclaims everything. Short-lived coroutines that complete are **not** a memory leak.

So why does this article exist? Because the real problems with overusing `launch {}` aren't about memory. They're about **correctness, ordering, and UI responsiveness** - and those problems are far sneakier than a leak. A leak shows up in a profiler. The bugs we're about to discuss show up as "users say the app feels weird" in a Slack message at 4 PM on a Friday.

---

## The Real Cost of an Unnecessary `launch`

When you write `viewModelScope.launch { ... }`, four things happen that wouldn't happen if you just called the code directly:

1. **You lose synchronous ordering.** The block doesn't execute *now*. It's dispatched. By default, `viewModelScope` uses `Dispatchers.Main`, which posts the block to the main thread's message queue. Even on the main thread, the block runs **after** the current call returns - not during it.

2. **You lose the return value.** `launch` returns a `Job`, not whatever your code produced. If anything downstream needed that value, you've silently broken the contract.

3. **You weaken exception handling.** Exceptions thrown inside `launch` don't propagate to the caller. They go to the `CoroutineExceptionHandler` (or crash the scope). A function that used to throw cleanly now fails silently or in a confusing place.

4. **You create interleaving opportunities.** Two `launch` blocks fired back-to-back can execute in either order. If they touch the same state, you've introduced a race that didn't exist before.

That last one is the killer, and it's the root cause of the `TextField` bug we'll get to in a moment.

---

## Offender #1: The Useless Launch

Here's a real pattern I see constantly:

```kotlin
private fun reduceProfile() {
    viewModelScope.launch {
        val user = getContentState().songViewData?.owner
        if (user != null) {
            Nexty.put(user.id, user)
            setAction(Action.OnProfile(user.id))
        }
    }
}
```

Looks fine, right? It's in a ViewModel, it uses `viewModelScope`, it looks *professional*.

Now let's ask three questions:

- Is `getContentState()` suspending? No - it just reads a `MutableStateFlow.value`.
- Is `Nexty.put()` suspending? No - it's a synchronous cache write.
- Is `setAction()` suspending? No - it posts a value to another `MutableStateFlow`.

**There is zero asynchronous work happening here.** You've created a coroutine to do three things that could be done directly in microseconds - and instead, you've deferred all of them to the next message queue cycle. If the caller depended on `setAction` being visible immediately after this function returns, congratulations: you've created a bug that won't reproduce on your machine.

The fix:

```kotlin
private fun reduceProfile() {
    val user = state.songViewData?.owner
    if (user != null) {
        Nexty.put(user.id, user)
        setAction(Action.OnProfile(user.id))
    }
}
```

Same intent. Synchronous. Predictable.

> **The rule of thumb:** If none of the calls inside your `launch {}` are `suspend` functions, and you're not switching dispatchers - you don't need a coroutine. Full stop.

---

## Offender #2: The TextField Coroutine (A Special Kind of Crime)

This one deserves its own section, because it doesn't just defer work - it actively breaks your UI in a way that's miserable to debug.

```kotlin
private fun reduceOnAlbumName(value: TextFieldValue) {
    viewModelScope.launch {
        updateState { state.copy(albumName = value) }
    }
}
```

To understand why this breaks, you need to understand what `viewModelScope.launch {}` actually does on the main thread. By default, the dispatcher is `Dispatchers.Main` - **not** `Dispatchers.Main.immediate`. The difference matters enormously here:

- `Dispatchers.Main` always **posts** the block to the main looper. Even if you're already on the main thread, the block executes on the next loop iteration.
- `Dispatchers.Main.immediate` runs the block synchronously if you're already on the main thread.

So every keystroke flows through this pipeline:

1. User types a character. Compose updates its internal text state and calls your `onValueChange`.
2. Your `onValueChange` calls `reduceOnAlbumName`, which schedules a `launch` block.
3. The current frame finishes. Compose may already be drawing the *next* frame with the user's character.
4. Eventually, the looper runs your `launch` block, which calls `updateState` with the `TextFieldValue` from step 1.
5. That state update flows back into the `TextField` as a "new" value - but the user has already typed more characters in the meantime.
6. Compose dutifully overwrites the user's in-progress input with stale state.

The visible symptoms:

- The text field **flickers** as stale values overwrite fresh ones.
- The **cursor jumps backward** to the position from a previous frame.
- **Fast typing drops characters.** This is the killer one.
- **IME composition state gets corrupted**, especially for languages using composition (Japanese, Korean, Chinese).

The fix:

```kotlin
private fun reduceOnAlbumName(value: TextFieldValue) {
    updateState(
        state.copy(albumName = value)
    )
}
```

Direct. Synchronous. The state update completes before `onValueChange` returns, so Compose sees a consistent picture: the text it just sent you is the text now in your `StateFlow`, and there's no stale value waiting in a message queue to overwrite the next keystroke.

> **The rule:** Never route `TextFieldValue` updates through `launch`. If you genuinely need a coroutine for some reason (e.g., you want to debounce a save-to-disk side effect), do the state update synchronously and launch a *separate* coroutine for the side effect.

---

## Offender #3: The `async`/`await` Anti-Pattern

This one is rarer but more embarrassing when you spot it in code review:

```kotlin
viewModelScope.launch {
    val user = async { repository.fetchUser(id) }.await()
    _state.value = State.Loaded(user)
}
```

`async { x }.await()` is a more expensive way to write `x`. The whole point of `async` is to start work that you'll `await` *later*, after starting other concurrent work. If you `await` immediately, you've added a `Deferred` allocation and a coroutine for no reason.

The fix:

```kotlin
viewModelScope.launch {
    val user = repository.fetchUser(id)
    _state.value = State.Loaded(user)
}
```

`async` only earns its keep when you have two or more independent suspending operations:

```kotlin
viewModelScope.launch {
    val userDeferred = async { repository.fetchUser(id) }
    val prefsDeferred = async { repository.fetchPrefs(id) }
    _state.value = State.Loaded(userDeferred.await(), prefsDeferred.await())
}
```

That's the legitimate use case. Anything else is ceremony.

---

## Offender #4: `withContext(Dispatchers.Main)` Inside a `viewModelScope` Coroutine

```kotlin
viewModelScope.launch {
    val data = withContext(Dispatchers.IO) { repository.load() }
    withContext(Dispatchers.Main) {
        _state.value = State.Loaded(data)
    }
}
```

The second `withContext` is pure noise. `viewModelScope` already uses `Dispatchers.Main.immediate` for the *outer* `launch` context (technically, `SupervisorJob() + Dispatchers.Main.immediate`). After the `IO` block returns, you're back on the main thread automatically.

The fix:

```kotlin
viewModelScope.launch {
    val data = withContext(Dispatchers.IO) { repository.load() }
    _state.value = State.Loaded(data)
}
```

And honestly, if `repository.load()` is a properly written `suspend` function, it should switch dispatchers internally (`withContext(Dispatchers.IO)` inside the repository), and you shouldn't need any dispatcher switching in the ViewModel at all. Push dispatcher concerns down to the layer that owns the blocking work.

---

## Offender #5: Launching from `init {}` to Collect a Flow

```kotlin
init {
    viewModelScope.launch {
        repository.userFlow.collect { user ->
            _state.value = _state.value.copy(user = user)
        }
    }
}
```

This works, but it has a subtle problem: the flow is collected *eagerly* from the moment the ViewModel is constructed, even if no UI is observing the ViewModel's state yet. For a cold flow backed by an expensive operation (a database query, a network connection), you're doing work that nobody is consuming.

The idiomatic replacement is `stateIn`:

```kotlin
val state: StateFlow<State> = repository.userFlow
    .map { user -> State(user = user) }
    .stateIn(
        scope = viewModelScope,
        started = SharingStarted.WhileSubscribed(5_000),
        initialValue = State.initial()
    )
```

`WhileSubscribed(5_000)` means: start collecting when the UI subscribes, keep collecting for 5 seconds after the last subscriber leaves (to survive config changes), then stop. No explicit `launch`. No manual state copying. Cancellation handled for you.

---

## So When *Should* You Use a Coroutine?

Coroutines are genuinely fantastic. Here's when you actually need them:

**Use a coroutine when you:**
- Call a `suspend` function that does real async work (network, database, `delay()`).
- Need to switch to a different dispatcher *and that switch isn't already handled inside the suspend function you're calling*.
- Need to run work **concurrently** with `async`/`await` (note: concurrently, not sequentially).
- Need structured concurrency to cancel a group of related operations together.
- Need to collect a `Flow` and you can't use `stateIn`/`shareIn` instead.

**Don't use a coroutine when you:**
- Just read from a `StateFlow` or `MutableStateFlow`.
- Call your own synchronous functions.
- Update UI state with values that are already in memory.
- Want to feel like a "real async developer" (we've all been there 👀).

---

## A Quick Gut-Check for Your Next PR

Before you wrap something in `viewModelScope.launch {}`, ask yourself:

1. Is there a `suspend` call somewhere inside this block?
2. Am I switching dispatchers, and is that switch not already handled deeper in the call stack?
3. If I remove the `launch {}` and call this directly, does anything actually break - or does it just *feel* less "asynchronous"?

If the answer to #1 and #2 is "no" - and #3 is "nothing breaks" - delete the coroutine. Your future self, your users, and your app's input responsiveness will thank you.

---

## TL;DR

- The problem with unnecessary `launch` blocks isn't memory leaks - it's **deferred execution, lost return values, weakened exception handling, and surprise interleaving.**
- `viewModelScope.launch {}` uses `Dispatchers.Main` by default, which **posts** to the looper. Even on the main thread, your code runs on the next loop iteration, not immediately.
- **Synchronous code doesn't need a coroutine.** Reading from a `StateFlow`, writing to a `StateFlow`, calling in-memory logic - all fine on the calling thread.
- **Never put `TextFieldValue` updates in a `launch` block.** The dispatcher posts the update for the next frame, which races with the user's typing and causes dropped characters, cursor jumps, and broken IME composition.
- `async { x }.await()` is just `x` with extra steps. Use `async` only when you have multiple concurrent operations.
- Don't `withContext(Dispatchers.Main)` from inside `viewModelScope` - you're already there.
- Prefer `stateIn`/`shareIn` over a `launch { flow.collect { ... } }` in `init {}`.

Write fewer coroutines. Write better coroutines. Your app will feel snappier, your code will be more predictable, and you'll spend a lot less time wondering why the text field is eating every third character.

---

*Found this useful? Drop a comment or share it with the dev on your team who wraps everything in a coroutine. You know who they are.*
