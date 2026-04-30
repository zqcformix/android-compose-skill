---
source_url: https://developer.android.com/develop/ui/compose/layouts/adaptive
volatility: medium
last_reviewed: 2026-04-30
compose_bom_verified: "2026.04.01"
---
# Adaptive Layouts in Jetpack Compose

Reference: https://developer.android.com/develop/ui/compose/layouts/adaptive

## Dependencies

```kotlin
// build.gradle.kts
implementation("androidx.compose.material3.adaptive:adaptive")
implementation("androidx.compose.material3.adaptive:adaptive-layout")
implementation("androidx.compose.material3.adaptive:adaptive-navigation")
implementation("androidx.compose.material3:material3-adaptive-navigation-suite")
```

---

## 1. WindowSizeClass

Three width-based breakpoints drive layout decisions:

| Class      | Width Range   | Typical Devices             |
|------------|---------------|-----------------------------|
| Compact    | < 600dp       | Phones in portrait          |
| Medium     | 600 - 840dp   | Tablets in portrait, foldables |
| Expanded   | > 840dp       | Tablets in landscape, desktops |

Height classes also exist (Compact < 480dp, Medium 480-900dp, Expanded > 900dp) but width is the primary driver.

### Computing WindowSizeClass

```kotlin
import androidx.compose.material3.adaptive.currentWindowAdaptiveInfo

@Composable
fun AdaptiveScreen() {
    val adaptiveInfo = currentWindowAdaptiveInfo()
    val windowSizeClass = adaptiveInfo.windowSizeClass

    when (windowSizeClass.windowWidthSizeClass) {
        WindowWidthSizeClass.COMPACT -> CompactLayout()
        WindowWidthSizeClass.MEDIUM -> MediumLayout()
        WindowWidthSizeClass.EXPANDED -> ExpandedLayout()
    }
}
```

### Branching UI by Size Class

```kotlin
@Composable
fun ProductScreen() {
    val widthClass = currentWindowAdaptiveInfo()
        .windowSizeClass.windowWidthSizeClass

    if (widthClass == WindowWidthSizeClass.EXPANDED) {
        // Side-by-side: product list + detail
        Row(Modifier.fillMaxSize()) {
            ProductList(Modifier.weight(1f))
            ProductDetail(Modifier.weight(2f))
        }
    } else {
        // Stacked: single-pane navigation
        ProductList(Modifier.fillMaxSize())
    }
}
```

---

## 2. Canonical Layouts

Google recommends three canonical layout patterns for adaptive apps:

### List-Detail

A scrollable list beside a detail pane. On compact screens, only one pane shows at a time. Use `ListDetailPaneScaffold`.

### Supporting Pane

A main content area with a secondary supporting pane (e.g., comments, properties). Use `SupportingPaneScaffold`.

### Feed

A single column on compact screens that becomes a multi-column grid on wider screens. Use `LazyVerticalGrid` or `LazyVerticalStaggeredGrid` with adaptive column counts:

```kotlin
@Composable
fun FeedLayout() {
    val widthClass = currentWindowAdaptiveInfo()
        .windowSizeClass.windowWidthSizeClass

    val columns = when (widthClass) {
        WindowWidthSizeClass.COMPACT -> 1
        WindowWidthSizeClass.MEDIUM -> 2
        else -> 3
    }

    LazyVerticalGrid(
        columns = GridCells.Fixed(columns),
        contentPadding = PaddingValues(16.dp),
        horizontalArrangement = Arrangement.spacedBy(16.dp),
        verticalArrangement = Arrangement.spacedBy(16.dp),
    ) {
        items(feedItems) { item ->
            FeedCard(item)
        }
    }
}
```

---

## 3. ListDetailPaneScaffold

Provides automatic two-pane or single-pane behavior based on window size.

```kotlin
import androidx.compose.material3.adaptive.navigationsuite.*
import androidx.compose.material3.adaptive.layout.*
import androidx.compose.material3.adaptive.navigation.*

@Composable
fun ListDetailScreen() {
    val navigator = rememberListDetailPaneScaffoldNavigator<String>()

    BackHandler(navigator.canNavigateBack()) {
        navigator.navigateBack()
    }

    ListDetailPaneScaffold(
        directive = navigator.scaffoldDirective,
        value = navigator.scaffoldValue,
        listPane = {
            AnimatedPane {
                ItemList(
                    onItemClick = { itemId ->
                        navigator.navigateTo(
                            ListDetailPaneScaffoldRole.Detail,
                            itemId,
                        )
                    },
                )
            }
        },
        detailPane = {
            AnimatedPane {
                val itemId = navigator.currentDestination
                    ?.contentKey
                ItemDetail(itemId = itemId)
            }
        },
    )
}
```

Key points:
- `rememberListDetailPaneScaffoldNavigator` manages pane state and back navigation.
- On compact screens the scaffold shows one pane at a time; on expanded screens both panes are visible.
- Wrap pane content in `AnimatedPane` for transition animations.

---

## 4. SupportingPaneScaffold

Main content area with a collapsible supporting pane.

```kotlin
@Composable
fun SupportingPaneScreen() {
    val navigator = rememberSupportingPaneScaffoldNavigator()

    BackHandler(navigator.canNavigateBack()) {
        navigator.navigateBack()
    }

    SupportingPaneScaffold(
        directive = navigator.scaffoldDirective,
        value = navigator.scaffoldValue,
        mainPane = {
            AnimatedPane {
                MainContent(
                    onShowSupporting = {
                        navigator.navigateTo(
                            SupportingPaneScaffoldRole.Supporting,
                        )
                    },
                )
            }
        },
        supportingPane = {
            AnimatedPane {
                SupportingContent()
            }
        },
    )
}
```

On compact screens the supporting pane overlays or replaces the main pane. On expanded screens both display side by side.

---

## 5. NavigationSuiteScaffold

> **Stable.** `NavigationSuiteScaffold` ships in `androidx.compose.material3:material3-adaptive-navigation-suite`. As of 1.0.0-alpha07 it is no longer experimental and can be used directly in production without `@OptIn(ExperimentalMaterial3AdaptiveNavigationSuiteApi::class)`.
> Reference: https://developer.android.com/develop/ui/compose/layouts/adaptive/build-adaptive-navigation

Automatically selects the correct navigation component based on screen size:
- **Compact** -> Bottom navigation bar
- **Medium** -> Navigation rail
- **Expanded** -> Permanent navigation drawer

```kotlin
import androidx.compose.material3.adaptive.navigationsuite.NavigationSuiteScaffold

enum class Destination(val label: String, val icon: ImageVector) {
    Home("Home", Icons.Default.Home),
    Search("Search", Icons.Default.Search),
    Profile("Profile", Icons.Default.Person),
}

@Composable
fun AppScaffold() {
    var currentDestination by remember { mutableStateOf(Destination.Home) }

    NavigationSuiteScaffold(
        navigationSuiteItems = {
            Destination.entries.forEach { destination ->
                item(
                    icon = { Icon(destination.icon, contentDescription = null) },
                    label = { Text(destination.label) },
                    selected = currentDestination == destination,
                    onClick = { currentDestination = destination },
                )
            }
        },
    ) {
        // Screen content
        when (currentDestination) {
            Destination.Home -> HomeScreen()
            Destination.Search -> SearchScreen()
            Destination.Profile -> ProfileScreen()
        }
    }
}
```

### 1.4 New APIs: Decomposable NavigationSuite and Custom Types

Material3 1.4 exposes the internal building blocks of `NavigationSuiteScaffold`, enabling fine-grained customization without rewriting the entire scaffold:

- **`NavigationSuite`** -- renders only the navigation container (no main content slot), so it can be embedded into arbitrary layouts on its own.
- **`NavigationSuiteItem`** -- a single-item type that can be placed directly in custom layouts, bypassing the `navigationSuiteItems { item(...) }` DSL.
- **`NavigationSuiteColors`** -- unified override of container and content colors across the bar, rail, and drawer forms.
- **`navigationSuiteType` lambda parameter** -- a custom function that returns a `NavigationSuiteType` based on `WindowAdaptiveInfo`, used to force a specific form or to smooth transitions across breakpoints.
- **Optional primary action slot** -- renders a prominent primary action button (such as a FAB) in the rail/drawer forms; automatically hidden or collapsed in the compact form.

```kotlin
NavigationSuiteScaffold(
    navigationSuiteItems = { /* item(...) */ },
    navigationSuiteType = { adaptiveInfo ->
        // Example: force medium to also use the bar form
        if (adaptiveInfo.windowSizeClass.windowWidthSizeClass == WindowWidthSizeClass.EXPANDED)
            NavigationSuiteType.NavigationDrawer
        else NavigationSuiteType.NavigationBar
    },
    navigationSuiteColors = NavigationSuiteDefaults.colors(/* ... */),
    primaryActionContent = {
        FloatingActionButton(onClick = { /* ... */ }) {
            Icon(Icons.Default.Add, contentDescription = "New")
        }
    },
) { /* content */ }
```

Reference: https://developer.android.com/reference/kotlin/androidx/compose/material3/adaptive/navigationsuite/package-summary

---

## 6. Foldable Support

Detect foldable device postures to avoid placing critical content across the hinge.

```kotlin
import androidx.compose.material3.adaptive.currentWindowAdaptiveInfo
import androidx.window.layout.FoldingFeature

@Composable
fun FoldAwareLayout() {
    val adaptiveInfo = currentWindowAdaptiveInfo()
    val foldingFeature = adaptiveInfo.windowPosture
        .foldingFeatures.firstOrNull()

    if (foldingFeature != null &&
        foldingFeature.state == FoldingFeature.State.HALF_OPENED
    ) {
        // Tabletop mode: content above hinge, controls below
        TwoZoneLayout(foldingFeature)
    } else {
        // Normal flat or fully open layout
        StandardLayout()
    }
}

@Composable
fun TwoZoneLayout(foldingFeature: FoldingFeature) {
    Column(Modifier.fillMaxSize()) {
        // Top zone: main content (video, image, etc.)
        Box(Modifier.weight(1f)) {
            VideoPlayer()
        }
        // Bottom zone: controls
        Box(Modifier.weight(1f)) {
            PlaybackControls()
        }
    }
}
```

Key considerations:
- `FoldingFeature.State.HALF_OPENED` indicates tabletop or book posture.
- `FoldingFeature.orientation` tells you if the fold is horizontal (tabletop) or vertical (book).
- Avoid placing interactive elements directly on the fold/hinge area.

---

## 7. FlowRow and FlowColumn

Wrap children to the next line/column when they exceed available space. Ideal for tags, chips, and filters.

```kotlin
import androidx.compose.foundation.layout.FlowRow
import androidx.compose.foundation.layout.FlowColumn

@Composable
fun ChipGroup(tags: List<String>) {
    FlowRow(
        modifier = Modifier.padding(8.dp),
        horizontalArrangement = Arrangement.spacedBy(8.dp),
        verticalArrangement = Arrangement.spacedBy(8.dp),
    ) {
        tags.forEach { tag ->
            FilterChip(
                selected = false,
                onClick = { /* toggle */ },
                label = { Text(tag) },
            )
        }
    }
}

@Composable
fun VerticalChipGroup(tags: List<String>) {
    FlowColumn(
        modifier = Modifier
            .fillMaxWidth()
            .height(200.dp),
        verticalArrangement = Arrangement.spacedBy(8.dp),
        horizontalArrangement = Arrangement.spacedBy(8.dp),
    ) {
        tags.forEach { tag ->
            AssistChip(
                onClick = { /* action */ },
                label = { Text(tag) },
            )
        }
    }
}
```

---

## 8. Adaptive Do's and Don'ts

### DO

- Use `WindowSizeClass` for all layout branching decisions.
- Use canonical layout scaffolds (`ListDetailPaneScaffold`, `SupportingPaneScaffold`) instead of building custom multi-pane logic.
- Use `NavigationSuiteScaffold` to let the system pick the right navigation pattern.
- Test on phones, tablets, foldables, and desktop/ChromeOS.
- Use `FlowRow`/`FlowColumn` for content that should wrap naturally.
- Handle back navigation with `BackHandler` when using pane scaffolds.
- Provide previews at multiple size classes using `@PreviewScreenSizes`.

### DON'T

- Hard-code pixel dimensions or breakpoints manually; rely on `WindowSizeClass`.
- Assume a single-pane layout -- your app may run on tablets, foldables, or desktop.
- Use screen density or resolution to make layout decisions; use dp-based size classes.
- Place interactive content across a foldable hinge area.
- Create separate Activity or Fragment per screen size; use one adaptive Composable tree.
- Ignore the medium size class -- many foldables and small tablets fall in this range.
