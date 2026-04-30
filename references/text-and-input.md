---
source_url: https://developer.android.com/develop/ui/compose/text
volatility: medium
last_reviewed: 2026-04-30
compose_bom_verified: "2026.04.01"
---
# Compose Text and Input

Reference: https://developer.android.com/develop/ui/compose/text

---

## 1. Displaying Text

### Text Composable

```kotlin
Text(
    text = "Hello, Compose!",
    color = Color.DarkGray,
    fontSize = 20.sp,
    fontWeight = FontWeight.Bold,
    textAlign = TextAlign.Center,
    overflow = TextOverflow.Ellipsis,
    maxLines = 2,
    modifier = Modifier.fillMaxWidth(),
)
```

### AnnotatedString for Rich Text

Use `buildAnnotatedString` for mixed styling within a single `Text`.

```kotlin
Text(
    text = buildAnnotatedString {
        append("Normal ")
        withStyle(SpanStyle(fontWeight = FontWeight.Bold)) {
            append("bold")
        }
        append(" and ")
        withStyle(SpanStyle(fontStyle = FontStyle.Italic, color = Color.Blue)) {
            append("italic blue")
        }
    },
)
```

### Clickable Links with LinkAnnotation

```kotlin
Text(
    text = buildAnnotatedString {
        append("Read our ")
        withLink(LinkAnnotation.Url("https://example.com")) {
            withStyle(SpanStyle(color = Color.Blue, textDecoration = TextDecoration.Underline)) {
                append("privacy policy")
            }
        }
    },
)
```

---

## 2. TextField / OutlinedTextField

New code **must** use the `TextFieldState`-based API (stable since Material3 1.4). The legacy `value` + `onValueChange` overloads still exist for compatibility but are officially "soft-deprecated"; every `TextField` / `OutlinedTextField` example in this reference is state-based. Benefits of `TextFieldState`: more reliable cursor / IME interaction, fewer recompositions, a built-in undo stack, and declarative input and display transformations.

```kotlin
@Composable
fun NoteInput(modifier: Modifier = Modifier) {
    val state = rememberTextFieldState()

    TextField(
        state = state,
        lineLimits = TextFieldLineLimits.MultiLine(minHeightInLines = 3),
        modifier = modifier.fillMaxWidth(),
    )

    // Read current text via state.text (CharSequence)
    Text("Characters: ${state.text.length}")
}
```

### Using InputTransformation

Apply input constraints declaratively instead of filtering in `onValueChange`.

```kotlin
val state = rememberTextFieldState()

TextField(
    state = state,
    inputTransformation = InputTransformation.maxLength(100),
    modifier = Modifier.fillMaxWidth(),
)
```

### KeyboardOptions / KeyboardType

Use `keyboardOptions = KeyboardOptions(keyboardType = ...)` to specify the soft keyboard form. Compose Foundation **1.12.0-alpha** adds the following `KeyboardType` values:

| `KeyboardType` | Purpose | Version |
|---|---|---|
| `Text` / `Number` / `Phone` / `Email` / `Password` / `Uri` / `NumberPassword` | Existing types | — |
| `Date` | Date input keyboard | 1.12+ |
| `Time` | Time input keyboard | 1.12+ |
| `Datetime` | Date + time input keyboard | 1.12+ |
| `Decimal` | Signed decimal input | 1.12+ |

```kotlin
TextField(
    state = state,
    keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Decimal),
)
```

> **D-pad navigation**: D-pad navigation inside a TextField is enabled by default (the original `ComposeFoundationFlags.isTextFieldDpadNavigationEnabled` flag was removed in 1.12+); no manual opt-in required.

### Using OutputTransformation

Format displayed text without changing the underlying value (e.g., phone number formatting).

```kotlin
val state = rememberTextFieldState()

TextField(
    state = state,
    outputTransformation = PhoneNumberOutputTransformation,
)

object PhoneNumberOutputTransformation : OutputTransformation {
    override fun TextFieldBuffer.transformOutput() {
        if (length >= 4) insert(3, "-")
        if (length >= 8) insert(7, "-")
    }
}
```

### Migrating from the Controlled Value API (`value` + `onValueChange`)

Official migration guide: https://developer.android.com/develop/ui/compose/text/migrate-state-based

| Legacy API | New API |
|---|---|
| `value = text, onValueChange = { text = it }` | `state = rememberTextFieldState(text)` |
| `singleLine = true` | `lineLimits = TextFieldLineLimits.SingleLine` |
| `maxLines = N` | `lineLimits = TextFieldLineLimits.MultiLine(maxHeightInLines = N)` |
| Hand-written filtering inside `onValueChange` (digits, length, etc.) | `inputTransformation = InputTransformation { ... }` or `InputTransformation.maxLength(N)` |
| `VisualTransformation` (manual `OffsetMapping`) | `outputTransformation = OutputTransformation { ... }` (automatic offset mapping) |
| Programmatic batch updates (build a string, then re-set `value`) | `state.edit { ... }` or `state.setTextAndPlaceCursorAtEnd("...")` |
| `PasswordVisualTransformation()` | `SecureTextField` / `OutlinedSecureTextField` (see Section 3) |

Read the current value via `state.text` (`CharSequence`). Observe changes with `snapshotFlow { state.text }` -- do not write `onValueChange` callbacks anymore.

---

## 3. SecureTextField

Built-in password field with visibility toggle. Replaces manual `PasswordVisualTransformation` setup.

```kotlin
@Composable
fun LoginPassword(modifier: Modifier = Modifier) {
    val state = rememberTextFieldState()

    SecureTextField(
        state = state,
        label = { Text("Password") },
        modifier = modifier.fillMaxWidth(),
    )
}
```

`OutlinedSecureTextField` provides the outlined variant:

```kotlin
OutlinedSecureTextField(
    state = state,
    label = { Text("Password") },
    modifier = Modifier.fillMaxWidth(),
)
```

---

## 4. Text AutoSize

Automatically scales text font size to fit within a container.

```kotlin
Text(
    text = "This text scales to fit",
    autoSize = TextAutoSize.StepBased(
        minFontSize = 10.sp,
        maxFontSize = 24.sp,
        stepSize = 2.sp,
    ),
    maxLines = 1,
    modifier = Modifier.fillMaxWidth(),
)
```

- `minFontSize` / `maxFontSize` -- bounds for auto-scaling.
- `stepSize` -- increment between candidate sizes (smaller = more precise, slower).
- Works best with `maxLines` set to prevent unexpected wrapping.

---

## 5. Autofill

Native autofill support for text fields. The system fills credentials, addresses, and other saved data.

```kotlin
@Composable
fun LoginForm(modifier: Modifier = Modifier) {
    val emailState = rememberTextFieldState()
    val passwordState = rememberTextFieldState()

    Column(modifier = modifier) {
        TextField(
            state = emailState,
            label = { Text("Email") },
            autofillType = AutofillType.EmailAddress,
            modifier = Modifier.fillMaxWidth(),
        )
        SecureTextField(
            state = passwordState,
            label = { Text("Password") },
            autofillType = AutofillType.Password,
            modifier = Modifier.fillMaxWidth(),
        )
    }
}
```

Common `AutofillType` values: `EmailAddress`, `Password`, `NewPassword`, `Username`, `PersonFullName`, `PostalAddress`, `CreditCardNumber`, `PhoneNumber`.

---

## 6. Fonts and Typography

### Custom FontFamily from Resources

```kotlin
val AppFontFamily = FontFamily(
    Font(R.font.poppins_regular, FontWeight.Normal),
    Font(R.font.poppins_medium, FontWeight.Medium),
    Font(R.font.poppins_bold, FontWeight.Bold),
    Font(R.font.poppins_italic, FontWeight.Normal, FontStyle.Italic),
)

Text(
    text = "Custom Font",
    fontFamily = AppFontFamily,
    fontWeight = FontWeight.Medium,
)
```

### Downloadable Google Fonts

```kotlin
val provider = GoogleFont.Provider(
    providerAuthority = "com.google.android.gms.fonts",
    providerPackage = "com.google.android.gms",
    certificates = R.array.com_google_android_gms_fonts_certs,
)

val RobotoFlex = FontFamily(
    Font(googleFont = GoogleFont("Roboto Flex"), fontProvider = provider),
)

Text(text = "Downloadable", fontFamily = RobotoFlex)
```

### Variable Fonts

```kotlin
val displayLargeFontVariation = FontVariation.Settings(
    FontVariation.weight(700),
    FontVariation.width(75f),
    FontVariation.slant(-6f),
)

val DisplayFont = Font(
    R.font.roboto_flex,
    variationSettings = displayLargeFontVariation,
)
```

---

## 7. Text Selection and Copy

By default, `Text` is not selectable. Wrap with `SelectionContainer` to allow copy.

```kotlin
SelectionContainer {
    Column {
        Text("You can select this text.")
        Text("This text is also selectable.")
        DisableSelection {
            Text("But NOT this text.")
        }
        Text("Back to selectable.")
    }
}
```

- `SelectionContainer` -- enables text selection and copy for all child `Text` composables.
- `DisableSelection` -- excludes specific children from selection.

---

## 8. Styling Patterns

### TextStyle Properties

```kotlin
Text(
    text = "Styled text",
    style = TextStyle(
        fontSize = 18.sp,
        lineHeight = 28.sp,
        letterSpacing = 0.5.sp,
        textDecoration = TextDecoration.Underline,
        textIndent = TextIndent(firstLine = 16.sp),
        shadow = Shadow(
            color = Color.Gray,
            offset = Offset(2f, 2f),
            blurRadius = 4f,
        ),
    ),
)
```

### Using Material Theme Typography

```kotlin
Text(
    text = "Headline",
    style = MaterialTheme.typography.headlineMedium,
)

// Override a single property from the theme style
Text(
    text = "Bold headline",
    style = MaterialTheme.typography.headlineMedium.copy(fontWeight = FontWeight.Bold),
)
```

### Inline Styling with buildAnnotatedString

```kotlin
Text(
    text = buildAnnotatedString {
        withStyle(ParagraphStyle(textAlign = TextAlign.Center)) {
            withStyle(SpanStyle(fontSize = 24.sp, fontWeight = FontWeight.Bold)) {
                appendLine("Title")
            }
            withStyle(SpanStyle(fontSize = 14.sp, color = Color.Gray)) {
                append("Subtitle text below the title")
            }
        }
    },
    modifier = Modifier.fillMaxWidth(),
)
```

- `SpanStyle` -- inline character-level styling (color, font size, weight, decoration).
- `ParagraphStyle` -- block-level styling (alignment, line height, text indent).
- The two can be nested: `ParagraphStyle` wraps `SpanStyle` blocks.
