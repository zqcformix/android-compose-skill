---
source_url: https://developer.android.com/develop/ui/compose/compositionlocal
volatility: medium
last_reviewed: 2026-04-30
compose_bom_verified: "2026.04.01"
---
# CompositionLocal

Reference: https://developer.android.com/develop/ui/compose/compositionlocal

## What is CompositionLocal?

CompositionLocal provides implicit data passing through the composition tree. Instead of threading values through every composable parameter, CompositionLocal allows ancestor composables to provide data that any descendant can read without intermediate composables being aware of it.

Think of it as scoped dependency injection for the composition tree.

## Two Types

### compositionLocalOf

Tracks reads at the composable level. When the provided value changes, **only composables that read this local** are invalidated and recomposed.

```kotlin
// Use when the value may change during the lifetime of the composition
val LocalAccentColor = compositionLocalOf<Color> {
    error("No accent color provided")
}
```

### staticCompositionLocalOf

Does **not** track reads. When the provided value changes, the **entire subtree** under the provider is recomposed. More efficient for values that rarely or never change because it avoids the overhead of read tracking.

```kotlin
// Use for stable values: context, configuration, analytics instances
val LocalAnalytics = staticCompositionLocalOf<AnalyticsTracker> {
    error("No AnalyticsTracker provided")
}
```

**Rule of thumb**: Use `staticCompositionLocalOf` when the value is set once and never changes (or changes extremely rarely). Use `compositionLocalOf` when the value may change and you want granular recomposition.

## Creating and Providing

### Step 1: Define the CompositionLocal

```kotlin
data class AppSpacing(
    val small: Dp = 4.dp,
    val medium: Dp = 8.dp,
    val large: Dp = 16.dp,
    val extraLarge: Dp = 24.dp,
)

val LocalSpacing = compositionLocalOf { AppSpacing() }
```

### Step 2: Provide a value

```kotlin
@Composable
fun MyApp() {
    val compactSpacing = AppSpacing(
        small = 2.dp,
        medium = 4.dp,
        large = 8.dp,
        extraLarge = 16.dp,
    )

    CompositionLocalProvider(LocalSpacing provides compactSpacing) {
        // All descendants can read LocalSpacing.current
        AppContent()
    }
}
```

### Step 3: Consume the value

```kotlin
@Composable
fun SpacedCard(title: String, content: String) {
    val spacing = LocalSpacing.current
    Column(modifier = Modifier.padding(spacing.large)) {
        Text(text = title)
        Spacer(modifier = Modifier.height(spacing.medium))
        Text(text = content)
    }
}
```

### Providing multiple locals at once

```kotlin
CompositionLocalProvider(
    LocalSpacing provides compactSpacing,
    LocalAccentColor provides Color.Magenta,
    LocalAnalytics provides analyticsTracker,
) {
    AppContent()
}
```

## Naming Convention

Always prefix with **`Local`**:

| Correct | Incorrect |
|---|---|
| `LocalSpacing` | `AppSpacing` |
| `LocalElevations` | `Elevations` |
| `LocalNavController` | `NavController` |
| `LocalAuthState` | `AuthCompositionLocal` |

This convention is consistent with the framework locals (`LocalContext`, `LocalDensity`, etc.) and makes CompositionLocals immediately recognizable in code.

## When to Use

CompositionLocal is appropriate for **cross-cutting concerns** that many composables across different levels of the tree need:

- **Theming**: custom color palettes, spacing systems, typography scales, elevation systems
- **Platform infrastructure**: context, density, layout direction, lifecycle
- **App-wide configuration**: feature flags set at the root, locale/i18n data
- **Design system tokens**: values that the entire UI tree should access uniformly

```kotlin
// Good: design system spacing used broadly across the app
val LocalSpacing = compositionLocalOf { AppSpacing() }

// Good: elevation system for consistent depth across components
val LocalElevations = compositionLocalOf { AppElevations() }
```

## When NOT to Use (Anti-patterns)

### Do not pass ViewModels via CompositionLocal

```kotlin
// BAD: ViewModel has a lifecycle tied to a specific screen
val LocalMyViewModel = compositionLocalOf<MyViewModel> {
    error("No ViewModel provided")
}

// GOOD: Pass ViewModel at the screen level, hoist state down
@Composable
fun MyScreen(viewModel: MyViewModel = hiltViewModel()) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()
    MyScreenContent(uiState = uiState, onAction = viewModel::onAction)
}
```

### Do not use for data specific to one subtree

```kotlin
// BAD: only a few composables need this
val LocalUserProfile = compositionLocalOf<UserProfile> { ... }

// GOOD: pass explicitly
@Composable
fun ProfileHeader(profile: UserProfile) { ... }
```

### Navigation controller: trade-offs

Passing `NavController` via CompositionLocal is controversial:

- **Pro**: Avoids threading navigation callbacks through deeply nested composables.
- **Con**: Tightly couples composables to the navigation framework; breaks preview and testing; makes composables non-reusable.
- **Preferred approach**: Hoist navigation events as lambda callbacks (`onNavigateToDetail: () -> Unit`) and call `navController.navigate()` at the screen level.

### Do not use for screen-specific data

Data relevant only within one screen should be passed as parameters or managed via the screen's ViewModel.

## Alternatives to Consider First

1. **Explicit parameters** -- Preferred when only a few composables need the data. Most readable and testable.
2. **Inversion of control** -- Let the parent handle logic and pass results down, rather than passing dependencies for the child to use.
3. **Slot APIs / content lambdas** -- Let the caller define content, removing the need for the callee to know about the data at all.

```kotlin
// Instead of passing a CompositionLocal for an icon...
@Composable
fun ActionButton(
    onClick: () -> Unit,
    icon: @Composable () -> Unit,  // slot API
    label: String,
) {
    Row(
        modifier = Modifier.clickable(onClick = onClick),
        verticalAlignment = Alignment.CenterVertically,
    ) {
        icon()
        Spacer(modifier = Modifier.width(8.dp))
        Text(text = label)
    }
}
```

## Built-in CompositionLocals

| CompositionLocal | Type | Description |
|---|---|---|
| `LocalContext` | `Context` | Current Android Context |
| `LocalDensity` | `Density` | Pixel density for dp/px conversions |
| `LocalConfiguration` | `Configuration` | Device configuration (screen size, orientation, locale) |
| `LocalLayoutDirection` | `LayoutDirection` | LTR or RTL layout direction |
| `LocalLifecycleOwner` | `LifecycleOwner` | Current lifecycle owner |
| `LocalView` | `View` | Underlying Android View hosting the composition |
| `LocalViewModelStoreOwner` | `ViewModelStoreOwner` | ViewModel store owner for the current scope |
| `LocalSavedStateRegistryOwner` | `SavedStateRegistryOwner` | Saved state registry owner |
| `LocalFocusManager` | `FocusManager` | Focus management within the composition |
| `LocalClipboardManager` | `ClipboardManager` | System clipboard access |
| `LocalHapticFeedback` | `HapticFeedback` | Haptic feedback triggers |
| `LocalTextInputService` | `TextInputService?` | Text input (soft keyboard) service |
| `LocalSoftwareKeyboardController` | `SoftwareKeyboardController?` | Show/hide software keyboard |
| `LocalWindowInfo` | `WindowInfo` | Window focus and size — use `containerSize` (`IntSize`, px) / `containerDpSize` (`DpSize`) for layout sizing |

Note on `LocalConfiguration` vs `LocalWindowInfo`: `LocalConfiguration` remains the right call for non-sizing queries (orientation, locale, font scale, UI mode, night mode). For **layout sizing**, prefer `LocalWindowInfo.current.containerSize` — see the next section.

Access any built-in local the same way:

```kotlin
@Composable
fun MyComposable() {
    val density = LocalDensity.current
    val windowInfo = LocalWindowInfo.current

    // containerSize is IntSize in pixels — accurate window size
    val widthPx = windowInfo.containerSize.width
    val heightPx = windowInfo.containerSize.height

    // Convert to dp when needed
    val widthDp = with(density) { widthPx.toDp() }
}
```

### Avoid `Configuration.screenWidthDp` / `screenHeightDp` for sizing

Android Studio's `ConfigurationScreenWidthHeight` lint inspection flags reading `LocalConfiguration.current.screenWidthDp` (or `screenHeightDp`) when the values are used to size a layout. The lint message:

> Configuration.screenWidthDp and Configuration.screenHeightDp have different insets behaviour depending on target SDK version, and are rounded to the nearest Dp. This means that using these values in composition to size a layout can result in issues, as these values do not accurately represent the actual available window size. Instead it is recommended to use WindowInfo.containerSize which accurately represents the window size.

Use `LocalWindowInfo.current.containerSize` instead — it returns the window's actual size in raw pixels (`IntSize`), no rounding. Convert to `Dp` via `LocalDensity` when you need it. A `containerDpSize: DpSize` companion property is also available (added in `compose-ui` 1.10.0-alpha03) if you want the dp form directly.

Caveat from the API doc: `containerSize` is the **window** size and **excludes insets** like system bars, so it does not necessarily equal the available space of your composition. If you need the area actually available for content, also consult the relevant `WindowInsets` (e.g. `WindowInsets.safeDrawing`) — but still prefer `containerSize` over `screenWidthDp` as your starting point.

`LocalConfiguration` is **still appropriate** for non-sizing queries: orientation, locale, font scale, UI mode (night mode, car mode, etc.). The lint only fires on `screenWidthDp` / `screenHeightDp`.
