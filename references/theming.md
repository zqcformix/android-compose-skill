---
source_url: https://developer.android.com/develop/ui/compose/designsystems
volatility: low
last_reviewed: 2026-04-30
compose_bom_verified: "2026.04.01"
---
# Jetpack Compose Theming

Reference for Material 3 theming, color systems, typography, shapes, custom design systems, and dark theme support.

> **Material3 1.4.0 is now stable (2025-09-24).** This stable release includes several default behavior changes; the most notable is that the selected-state label color of `NavigationBarItem` / `NavigationRailItem` changed from `onSurface` to `secondary` (see the Navigation Item Colors section below). Release notes: https://developer.android.com/jetpack/androidx/releases/compose-material3

Docs: https://developer.android.com/develop/ui/compose/designsystems

---

## Material 3 Theme Structure

MaterialTheme has three pillars: **color**, **typography**, and **shapes**.

```kotlin
@Composable
fun MyAppTheme(
    darkTheme: Boolean = isSystemInDarkTheme(),
    content: @Composable () -> Unit
) {
    MaterialTheme(
        colorScheme = if (darkTheme) DarkColorScheme else LightColorScheme,
        typography = AppTypography,
        shapes = AppShapes,
        content = content
    )
}
```

Wrap your app root in the theme composable, then access theme values anywhere via:
- `MaterialTheme.colorScheme` -- colors
- `MaterialTheme.typography` -- text styles
- `MaterialTheme.shapes` -- shape definitions

---

## Color System

### Defining Color Schemes

```kotlin
private val LightColorScheme = lightColorScheme(
    primary = Color(0xFF6750A4),
    onPrimary = Color.White,
    primaryContainer = Color(0xFFEADDFF),
    onPrimaryContainer = Color(0xFF21005D),
    secondary = Color(0xFF625B71),
    onSecondary = Color.White,
    background = Color(0xFFFFFBFE),
    surface = Color(0xFFFFFBFE),
    onBackground = Color(0xFF1C1B1F),
    onSurface = Color(0xFF1C1B1F),
)

private val DarkColorScheme = darkColorScheme(
    primary = Color(0xFFD0BCFF),
    onPrimary = Color(0xFF381E72),
    primaryContainer = Color(0xFF4F378B),
    onPrimaryContainer = Color(0xFFEADDFF),
    secondary = Color(0xFFCCC2DC),
    onSecondary = Color(0xFF332D41),
    background = Color(0xFF1C1B1F),
    surface = Color(0xFF1C1B1F),
    onBackground = Color(0xFFE6E1E5),
    onSurface = Color(0xFFE6E1E5),
)
```

### Dynamic Color (Android 12+)

```kotlin
@Composable
fun MyAppTheme(
    darkTheme: Boolean = isSystemInDarkTheme(),
    dynamicColor: Boolean = true,
    content: @Composable () -> Unit
) {
    val colorScheme = when {
        dynamicColor && Build.VERSION.SDK_INT >= Build.VERSION_CODES.S -> {
            val context = LocalContext.current
            if (darkTheme) dynamicDarkColorScheme(context)
            else dynamicLightColorScheme(context)
        }
        darkTheme -> DarkColorScheme
        else -> LightColorScheme
    }

    MaterialTheme(
        colorScheme = colorScheme,
        typography = AppTypography,
        shapes = AppShapes,
        content = content
    )
}
```

### Accessing Colors

```kotlin
Text(
    text = "Hello",
    color = MaterialTheme.colorScheme.primary
)
Surface(color = MaterialTheme.colorScheme.surface) { /* ... */ }
```

Key color roles: `primary`, `onPrimary`, `primaryContainer`, `onPrimaryContainer`, `secondary`, `tertiary`, `background`, `surface`, `surfaceVariant`, `error`, `outline`.

### Navigation Item Colors (1.4 behavior change)

As of Material3 1.4.0, the default selected-state label color of `NavigationBarItem` / `NavigationRailItem` changed from `onSurface` to `secondary`, so the selected item harmonizes with the color theme. To preserve the previous behavior, override it explicitly:

```kotlin
NavigationBarItem(
    selected = selected,
    onClick = onClick,
    icon = { Icon(icon, contentDescription = null) },
    label = { Text(label) },
    colors = NavigationBarItemDefaults.colors(
        // 1.4 default: MaterialTheme.colorScheme.secondary
        selectedTextColor = MaterialTheme.colorScheme.secondary,
        selectedIconColor = MaterialTheme.colorScheme.onSecondaryContainer,
        indicatorColor = MaterialTheme.colorScheme.secondaryContainer,
    ),
)
```

---

## Typography

### Defining Typography

```kotlin
val AppTypography = Typography(
    displayLarge = TextStyle(
        fontFamily = FontFamily.Default,
        fontWeight = FontWeight.Normal,
        fontSize = 57.sp,
        lineHeight = 64.sp,
        letterSpacing = (-0.25).sp
    ),
    headlineMedium = TextStyle(
        fontFamily = FontFamily.Default,
        fontWeight = FontWeight.Normal,
        fontSize = 28.sp,
        lineHeight = 36.sp,
    ),
    titleLarge = TextStyle(
        fontWeight = FontWeight.Bold,
        fontSize = 22.sp,
        lineHeight = 28.sp,
    ),
    bodyLarge = TextStyle(
        fontSize = 16.sp,
        lineHeight = 24.sp,
        letterSpacing = 0.5.sp
    ),
    labelSmall = TextStyle(
        fontWeight = FontWeight.Medium,
        fontSize = 11.sp,
        lineHeight = 16.sp,
        letterSpacing = 0.5.sp
    )
)
```

### Custom Fonts with Google Fonts

```kotlin
val provider = GoogleFont.Provider(
    providerAuthority = "com.google.android.gms.fonts",
    providerPackage = "com.google.android.gms",
    certificates = R.array.com_google_android_gms_fonts_certs
)

val robotoFontFamily = FontFamily(
    Font(googleFont = GoogleFont("Roboto"), fontProvider = provider),
    Font(googleFont = GoogleFont("Roboto"), fontProvider = provider, weight = FontWeight.Bold),
)

val AppTypography = Typography(
    bodyLarge = TextStyle(fontFamily = robotoFontFamily, fontSize = 16.sp),
    titleLarge = TextStyle(fontFamily = robotoFontFamily, fontWeight = FontWeight.Bold, fontSize = 22.sp),
)
```

### Accessing Typography

```kotlin
Text(text = "Title", style = MaterialTheme.typography.titleLarge)
Text(text = "Body", style = MaterialTheme.typography.bodyMedium)
```

Scale levels: `displayLarge/Medium/Small`, `headlineLarge/Medium/Small`, `titleLarge/Medium/Small`, `bodyLarge/Medium/Small`, `labelLarge/Medium/Small`.

---

## Icons (Material Symbols)

> **The `androidx.compose.material.icons` library is no longer recommended.** Starting with Material 3 1.4, the official guidance is to use Google Fonts' **Material Symbols**, which is driven by a variable font that supports Filled/Outlined/Rounded/Sharp styles, weight, grade, and optical-size axes. It is also smaller and can be downloaded on demand.
>
> - Browse and download: https://fonts.google.com/icons
> - Official guide: https://developers.google.com/fonts/docs/material_symbols

After placing the downloaded font into `res/font/`, render icon codepoints with `FontFamily` or `Text` like any other font. You can also use a `downloadable-font` configuration to load asynchronously through the Google Fonts Provider, avoiding bundling the font in the APK:

```kotlin
val materialSymbols = FontFamily(
    Font(googleFont = GoogleFont("Material Symbols Outlined"), fontProvider = provider),
)

Text(
    text = "", // home codepoint
    fontFamily = materialSymbols,
    fontSize = 24.sp,
)
```

---

## Shapes

```kotlin
val AppShapes = Shapes(
    extraSmall = RoundedCornerShape(4.dp),
    small = RoundedCornerShape(8.dp),
    medium = RoundedCornerShape(12.dp),
    large = RoundedCornerShape(16.dp),
    extraLarge = RoundedCornerShape(28.dp)
)
```

Usage:

```kotlin
Surface(shape = MaterialTheme.shapes.medium) { /* ... */ }
Card(shape = MaterialTheme.shapes.large) { /* ... */ }
```

---

## Custom Design Systems with CompositionLocal

Extend MaterialTheme with app-specific tokens (spacing, elevation, etc.).

```kotlin
data class Spacing(
    val default: Dp = 0.dp,
    val extraSmall: Dp = 4.dp,
    val small: Dp = 8.dp,
    val medium: Dp = 16.dp,
    val large: Dp = 24.dp,
    val extraLarge: Dp = 32.dp
)

val LocalSpacing = staticCompositionLocalOf { Spacing() }

// Extension property for convenient access
val MaterialTheme.spacing: Spacing
    @Composable
    @ReadOnlyComposable
    get() = LocalSpacing.current
```

Provide in theme:

```kotlin
@Composable
fun MyAppTheme(
    darkTheme: Boolean = isSystemInDarkTheme(),
    content: @Composable () -> Unit
) {
    CompositionLocalProvider(
        LocalSpacing provides Spacing()
    ) {
        MaterialTheme(
            colorScheme = if (darkTheme) DarkColorScheme else LightColorScheme,
            typography = AppTypography,
            shapes = AppShapes,
            content = content
        )
    }
}
```

Usage:

```kotlin
Spacer(modifier = Modifier.height(MaterialTheme.spacing.medium))
Modifier.padding(MaterialTheme.spacing.small)
```

---

## Dark Theme

### Basic Pattern

```kotlin
@Composable
fun MyAppTheme(
    darkTheme: Boolean = isSystemInDarkTheme(),
    content: @Composable () -> Unit
) {
    val colorScheme = if (darkTheme) DarkColorScheme else LightColorScheme
    MaterialTheme(colorScheme = colorScheme, content = content)
}
```

### User-Togglable Theme

```kotlin
enum class ThemeMode { Light, Dark, System }

@Composable
fun MyAppTheme(
    themeMode: ThemeMode = ThemeMode.System,
    content: @Composable () -> Unit
) {
    val darkTheme = when (themeMode) {
        ThemeMode.Light -> false
        ThemeMode.Dark -> true
        ThemeMode.System -> isSystemInDarkTheme()
    }
    val colorScheme = if (darkTheme) DarkColorScheme else LightColorScheme
    MaterialTheme(colorScheme = colorScheme, content = content)
}
```

### Dark Theme Best Practices

- Use `surface` colors instead of `background` for elevated elements; M3 uses tonal elevation (subtle color shifts) rather than shadow overlays in dark mode.
- Avoid hardcoded colors. Always reference `MaterialTheme.colorScheme` so dark/light switching works automatically.
- Test with both themes during development. Use Android Studio preview annotations:

```kotlin
@Preview(name = "Light")
@Preview(name = "Dark", uiMode = Configuration.UI_MODE_NIGHT_YES)
@Composable
fun MyScreenPreview() {
    MyAppTheme { MyScreen() }
}
```

---

## Material Expressive (1.5.0 alpha progress)

Material Expressive extends Material 3 with richer motion, new component styles, and more expressive visual treatments.

> **Status (2026-04-22, 1.5.0-alpha18):** Material 3 1.5.0 as a whole is still in alpha, but **several API groups have moved to stable**. `materialExpressiveTheme` and `expressiveLightColorScheme` became stable in alpha18, along with a new `Material3ExpressiveApi` annotation that requires **no OptIn**, replacing the `@OptIn(ExperimentalMaterial3ExpressiveApi::class)` form needed during the alpha phase.
>
> Also moved to stable: `WavyProgressIndicator` (alpha18), `RippleThemeConfiguration` / `LocalRippleThemeConfiguration` (alpha18; the legacy material-ripple configuration APIs are deprecated), `TopAppBarScrollBehavior` (alpha17), `Typography` (alpha16), and motion scheme (alpha16).
>
> Release notes: https://developer.android.com/jetpack/androidx/releases/compose-material3

Key additions:
- **MotionScheme** -- new theme pillar for coordinated motion tokens (`MaterialTheme.motionScheme`)
- **MaterialExpressiveTheme** -- wraps MaterialTheme adding motion and expressive component defaults
- **New component variants** -- updated FABs, buttons, navigation bars with richer visual treatments
- **Emphasis system** -- built-in support for varying visual weight across components

```kotlin
// 1.5.0-alpha18: stable, no OptIn required
materialExpressiveTheme(
    colorScheme = expressiveLightColorScheme(),
    typography = typography,
    shapes = shapes,
    content = content
)
```

### API renames (breaking, during 1.5.0 alpha)

When upgrading to 1.5.0 alpha, replace the following parameter names:

- `TopAppBar` parameter `isAtTop` -> **`isAtStart`** (alpha16)
- Chip components (`FilterChip` / `ElevatedFilterChip` / `InputChip`) parameter `horizontalSpacing` -> **`horizontalArrangement`**, with the type changed from `Dp` to the new **`ChipArrangement`** class (alpha15+); these chips also gained shape-morphing overloads in alpha18

```kotlin
// Before (1.5.0-alpha14 and earlier)
TopAppBar(title = { Text("Title") }, isAtTop = true)
FilterChip(selected = s, onClick = c, label = { Text("L") }, horizontalSpacing = 8.dp)

// After (1.5.0-alpha16+)
TopAppBar(title = { Text("Title") }, isAtStart = true)
FilterChip(
    selected = s,
    onClick = c,
    label = { Text("L") },
    horizontalArrangement = ChipArrangement.Default,
)
```

Track progress: https://m3.material.io

---

## Theme Migration: M2 to M3

| M2 | M3 |
|----|-----|
| `MaterialTheme.colors` | `MaterialTheme.colorScheme` |
| `Colors(primary, secondary, ...)` | `lightColorScheme() / darkColorScheme()` |
| `primaryVariant` | `primaryContainer` |
| `secondaryVariant` | `secondaryContainer` / `tertiary` |
| `TextStyle` with `H1-H6, Body1-2` | `displayLarge-Small`, `bodyLarge-Small`, etc. |
| `Shapes(small, medium, large)` | `Shapes(extraSmall, small, medium, large, extraLarge)` |

### Migration Checklist

1. Update dependencies: replace `material` with `material3` artifact.
2. Replace `MaterialTheme { }` import from `androidx.compose.material3`.
3. Rename `colors` parameter to `colorScheme`; convert `Colors()` to `lightColorScheme()`/`darkColorScheme()`.
4. Migrate typography names (`H1` to `displayLarge`, `Body1` to `bodyLarge`, etc.).
5. Update shape references to include `extraSmall` and `extraLarge`.
6. Replace removed components (e.g., M2 `Scaffold` to M3 `Scaffold`, `TopAppBar` API changes).
7. Adopt `Surface` color roles (`surfaceVariant`, `surfaceContainer`) for proper tonal elevation.
8. Run the app in both light and dark themes to verify color correctness.
