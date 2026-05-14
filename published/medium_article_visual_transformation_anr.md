# Screen Froze for No Reason - Under the Hood of the Most Frustrating Bug I've Ever Fixed

*How a silent failure in VisualTransformation cost me hours of debugging*

---

There I was, staring at my screen. A freshly built registration flow. The UI looked great. The phone number field had a nice mask - `000-000-0000` - formatting input in real time as the user typed. Everything seemed fine during testing.

Then QA pinged me.

> "Hey, the screen freezes when I type my phone number."

My first reaction? *That can't be right.* I just tested this. I typed a number and it worked perfectly. I asked them to record a video. Sure enough - they tap the phone field, type a number, and the entire screen locks up. No crash. No error. No exception in Logcat. Just… frozen.

Welcome to one of the most frustrating bugs I've ever had to track down.

---

## The Setup

The feature was simple: a registration screen with a phone number field. To make it look polished, I implemented a `VisualTransformation` in Jetpack Compose. If you haven't used it before, `VisualTransformation` lets you display text in a formatted way without actually changing the underlying value. Perfect for things like credit cards, dates, and phone numbers.

Here's the implementation I wrote:

```kotlin
class PhoneVisualTransformation : VisualTransformation {
    private val mask: String = "000-000-0000"
    private val maskNumber: Char = '0'
    private val maxLength = mask.count { it == maskNumber }

    override fun filter(text: AnnotatedString): TransformedText {
        val trimmed = if (text.length > maxLength) text.take(maxLength) else text
        val annotatedString = buildAnnotatedString {
            var textIndex = 0
            for (maskChar in mask) {
                if (textIndex >= trimmed.length) break
                if (maskChar != maskNumber) {
                    append(maskChar)
                } else {
                    append(trimmed[textIndex++])
                }
            }
        }

        return TransformedText(annotatedString, PhoneOffsetMapper(mask, numberChar = maskNumber))
    }

    override fun equals(other: Any?): Boolean {
        if (this === other) return true
        if (other !is PhoneVisualTransformation) return false
        if (maskNumber != other.maskNumber) return false
        return true
    }

    override fun hashCode(): Int {
        return mask.hashCode()
    }
}

private class PhoneOffsetMapper(val mask: String, val numberChar: Char) : OffsetMapping {
    override fun originalToTransformed(offset: Int): Int {
        var noneDigitCount = 0
        var i = 0
        while (i < offset + noneDigitCount) {
            if (i < mask.length) {
                if (mask[i++] != numberChar) noneDigitCount++
            }
        }
        return offset + noneDigitCount
    }

    override fun transformedToOriginal(offset: Int): Int {
        return offset - mask.take(offset).count { it != numberChar }
    }
}
```

And here's how it was used in the Compose screen:

```kotlin
@Composable
fun RegistrationScreen(
    phoneNumber: TextFiedValue,
    onPhoneChange: (TextFieldValue) -> Unit,
    onSubmit: () -> Unit
) {
    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(24.dp),
        verticalArrangement = Arrangement.Center
    ) {
        Text(
            text = "Enter your phone number",
            style = MaterialTheme.typography.titleMedium,
            modifier = Modifier.padding(bottom = 8.dp)
        )

        OutlinedTextField(
            value = phoneNumber,
            onValueChange = onPhoneChange,
            label = { Text("Phone number") },
            placeholder = { Text("000-000-0000") },
            visualTransformation = PhoneVisualTransformation(),
            keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Phone),
            modifier = Modifier.fillMaxWidth()
        )

        Spacer(modifier = Modifier.height(16.dp))

        Button(
            onClick = onSubmit,
            modifier = Modifier.fillMaxWidth()
        ) {
            Text("Continue")
        }
    }
}
```

Clean. Simple. Looked right to me.

---

## The Debug Hell

My first instinct was the usual suspects. I checked for infinite recompositions. I looked for heavy work on the main thread. I added traces, checked the profiler. Nothing stood out. No obvious loops, no blocking calls.

Logcat? Silent. Not a single warning, not a single exception. The app wasn't crashing - it was just hanging. And that's the worst kind of bug, because there's nothing pointing at the cause.

I spent a good chunk of time questioning everything around the text field. Maybe it was the keyboard type. Maybe it was some state management issue. Maybe `remember` was behaving oddly. I refactored, re-tested, re-refactored.

Still froze.

Then I started looking more carefully at *when* exactly it froze. After some focused manual testing, I noticed a pattern: it only happened with certain phone numbers. Not all of them. Just some.

That was the clue I needed.

---

## The Actual Problem

I started comparing the numbers that worked vs. the ones that didn't. And then it clicked.

The numbers that caused the freeze all had **11 digits**. The ones that worked had 10.

Look at the mask again:

```kotlin
private val mask: String = "000-000-0000"
```

Count the `0`s. There are exactly **10** of them. So `maxLength` is 10.

Now look at `PhoneOffsetMapper.originalToTransformed`:

```kotlin
override fun originalToTransformed(offset: Int): Int {
    var noneDigitCount = 0
    var i = 0
    while (i < offset + noneDigitCount) {
        if (i < mask.length) {
            if (mask[i++] != numberChar) noneDigitCount++
        }
    }
    return offset + noneDigitCount
}
```

When Compose calculates cursor position, it calls `originalToTransformed` with the current offset. If the input has 11 characters and the offset is 11, but the mask only supports 10 - this loop has no exit path that terminates correctly. It just keeps running.

No crash. No exception. An **infinite loop** on the main thread, silently freezing the entire UI.

That's the ANR right there. The screen doesn't become unresponsive because of a network call or a database query. It becomes unresponsive because the offset mapper gets confused by input that's longer than the mask allows, and the loop spins forever.

And the really painful part? `VisualTransformation` gives you **zero indication** that something went wrong. No warning, no error, nothing in Logcat. It just quietly takes your app down.

---

## The Fix

Once I understood the root cause, the fix was obvious: **make sure the data you pass to your `VisualTransformation` can never exceed what the mask supports.**

In my case, the phone numbers being passed in were 11 digits - likely including a country code prefix (`+1` for US numbers, stored as the digit `1`). The mask assumed a 10-digit local format.

The solution was to either:

**Option A** - Update the mask to support 11-digit numbers:
```kotlin
private val mask: String = "0-000-000-0000"
```

**Option B** - Strip the country code before passing the number to the field, so the raw value is always 10 digits.

**Option C** - Add a strict guard in `onValueChange` to limit input to exactly `maxLength` characters before it even reaches the transformation:
```kotlin
onValueChange = { newValue ->
    if (newValue.length <= 10) {
        phoneNumber = newValue
    }
}
```

**Option D** - Add a strict guard in `originalToTransformed` to stop applying the mask if the number of characters are more than supported by mask:
```kotlin
override fun originalToTransformed(offset: Int): Int {
    var noneDigitCount = 0
    var i = 0
    while (i < offset + noneDigitCount) {
        if (i >= mask.length) break  // ← guard against overshooting the mask
        if (mask[i++] != numberChar) noneDigitCount++
    }
    return offset + noneDigitCount
}
```

We went with a combination of D just to be safe.

---

## The Lesson

Here's what I took away from this whole ordeal:

**`VisualTransformation` in Compose fails silently.** If your `OffsetMapping` receives an offset it can't handle cleanly, you won't get a helpful error. You'll get a frozen screen, a confused user, and a very confused developer staring at a perfectly healthy-looking Logcat.

So if you ever find yourself in this situation:

- Your screen freezes and you can't figure out why
- There are no exceptions, no crashes, no obvious errors
- You're using a `VisualTransformation` somewhere in the affected screen

**Check the data you're passing to it.** Specifically, check whether the actual input length can ever exceed what your mask is designed to handle. If it can - even in an edge case - you've found your bug.

The `filter` function might trim the text correctly, but the `OffsetMapping` will still be called with the original offset values. And if those offsets go out of bounds relative to your mask logic, all bets are off.

Be careful with your masks. Validate your input. And when the screen freezes for no reason - look at the quiet parts of your code first, because that's usually where the problem is hiding.

---

*Have you run into a similar silent failure in Compose? I'd love to hear about it in the comments.*
