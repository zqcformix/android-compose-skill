---
source_url: https://developer.android.com/develop/ui/compose/performance
volatility: high
last_reviewed: 2026-04-30
compose_bom_verified: "2026.04.01"
---
# Jetpack Compose Performance Best Practices

Reference: https://developer.android.com/develop/ui/compose/performance

---

## 1. Three Phases of Compose

Every frame in Compose goes through three sequential phases:

1. **Composition** - Determines *what* to show by running composable functions and building the UI tree.
2. **Layout** - Determines *where* to place elements (measure + place).
3. **Drawing** - Determines *how* to render pixels on screen.

The key optimization strategy is **skipping phases that have no changes**. If state is only read during Drawing, Compose can skip Composition and Layout entirely.

```
Frame N: [Composition] → [Layout] → [Drawing]
Frame N+1 (state read only in draw): [Drawing]  ← skipped 2 phases
```

---

## 2. Deferred State Reads (Most Impactful Pattern)

The single most effective optimization is deferring state reads to the latest possible phase. Pass lambdas instead of raw values so the state is read during Layout or Drawing rather than Composition.

### Bad: State read during Composition

```kotlin
@Composable
fun SnackDetail(scrollState: ScrollState) {
    // BAD: .value read during Composition, triggers recomposition every frame
    val offset = scrollState.value
    Column {
        Header(
            modifier = Modifier.offset(y = offset.dp)
        )
    }
}
```

Every scroll event triggers full recomposition of `SnackDetail` and all children.

### Good: State read deferred to Layout phase

```kotlin
@Composable
fun SnackDetail(scrollState: ScrollState) {
    Column {
        Header(
            // GOOD: lambda defers read to Layout phase, skips Composition entirely
            modifier = Modifier.offset {
                IntOffset(x = 0, y = scrollState.value)
            }
        )
    }
}
```

### Lambda-based modifier variants

| Value-based (reads in Composition) | Lambda-based (defers read) | Phase |
|---|---|---|
| `Modifier.offset(x, y)` | `Modifier.offset { IntOffset(x, y) }` | Layout |
| `Modifier.alpha(value)` | `Modifier.graphicsLayer { alpha = value }` | Drawing |
| `Modifier.background(color)` | `Modifier.drawBehind { drawRect(color) }` | Drawing |

### graphicsLayer for animation properties

```kotlin
@Composable
fun AnimatedAlpha(animatedAlpha: State<Float>) {
    Box(
        modifier = Modifier
            .graphicsLayer {
                // Read during Drawing phase only
                alpha = animatedAlpha.value
                scaleX = animatedAlpha.value
                scaleY = animatedAlpha.value
            }
    )
}
```

---

## 3. remember for Expensive Calculations

Use `remember` to cache results of expensive operations across recompositions. Without it, calculations run on every recomposition.

### Bad: Recalculates on every recomposition

```kotlin
@Composable
fun ContactsList(contacts: List<Contact>) {
    // BAD: sorts on every recomposition
    val sorted = contacts.sortedBy { it.lastName }

    LazyColumn {
        items(sorted, key = { it.id }) { contact ->
            ContactRow(contact)
        }
    }
}
```

### Good: Cached with remember

```kotlin
@Composable
fun ContactsList(contacts: List<Contact>) {
    // GOOD: only recalculates when contacts list changes
    val sorted = remember(contacts) {
        contacts.sortedBy { it.lastName }
    }

    LazyColumn {
        items(sorted, key = { it.id }) { contact ->
            ContactRow(contact)
        }
    }
}
```

### Filtering example

```kotlin
@Composable
fun SearchableList(
    items: List<Item>,
    query: String,
) {
    val filteredItems = remember(items, query) {
        items.filter { it.name.contains(query, ignoreCase = true) }
    }

    LazyColumn {
        items(filteredItems, key = { it.id }) { item ->
            ItemRow(item)
        }
    }
}
```

---

## 4. derivedStateOf for Rapidly Changing State

Use `derivedStateOf` when a state changes frequently but the derived value changes infrequently. It prevents recomposition until the derived result actually changes.

### Example: Show scroll-to-top button

```kotlin
@Composable
fun MessageList(messages: List<Message>) {
    val listState = rememberLazyListState()

    // BAD: recomposes on every scroll pixel
    // val showButton = listState.firstVisibleItemIndex > 0

    // GOOD: only recomposes when crossing the threshold
    val showScrollToTop by remember {
        derivedStateOf {
            listState.firstVisibleItemIndex > 0
        }
    }

    Scaffold(
        floatingActionButton = {
            if (showScrollToTop) {
                ScrollToTopButton(listState)
            }
        }
    ) {
        LazyColumn(state = listState) {
            items(messages, key = { it.id }) { message ->
                MessageRow(message)
            }
        }
    }
}
```

### Example: Derived formatting

```kotlin
@Composable
fun PriceDisplay(priceInCents: State<Int>) {
    // Only recomposes when the formatted string actually changes
    val formattedPrice by remember {
        derivedStateOf {
            "$${priceInCents.value / 100}.${"%02d".format(priceInCents.value % 100)}"
        }
    }

    Text(text = formattedPrice)
}
```

### When NOT to use `derivedStateOf`

The November 2025 *Deeper Performance Considerations* post sharpens the misuse
boundary: `derivedStateOf` is only a win when **(a)** the derivation is
non-trivial AND **(b)** the inputs change much more frequently than the derived
value. If the derivation is just a simple field read or boolean expression that
recomposes anyway, the bookkeeping cost of `derivedStateOf` (a snapshot
observer plus a memoization slot) typically exceeds the cost of recomputing
inline.

```kotlin
// BAD: trivial read wrapped in derivedStateOf — pure overhead.
val isEmpty by remember { derivedStateOf { items.isEmpty() } }

// GOOD: just read it.
val isEmpty = items.isEmpty()
```

Reach for `derivedStateOf` for cases like a scroll-threshold flag or an
expensive computed list where many input changes collapse into a single output
change. See https://android-developers.googleblog.com/2025/11/deeper-performance-considerations.html.

---

## 5. No Backwards Writes

Never write to state that has already been read during the current composition. This causes infinite recomposition loops and degraded performance.

### Anti-pattern: Infinite recomposition loop

```kotlin
@Composable
fun BadCounter() {
    var count by remember { mutableStateOf(0) }

    // BAD: writes to state during composition
    // Compose reads count, then writes count, then must recompose because count changed
    count++

    Text("Count: $count")
}
```

### Anti-pattern: Conditional state write during composition

```kotlin
@Composable
fun BadConditionalUpdate(items: List<Item>) {
    var itemCount by remember { mutableStateOf(0) }

    // BAD: writing to state during composition
    if (items.size != itemCount) {
        itemCount = items.size
    }

    Text("Items: $itemCount")
}
```

### Correct: Use SideEffect or derive directly

```kotlin
@Composable
fun GoodItemCount(items: List<Item>) {
    // GOOD: derive directly, no separate state needed
    Text("Items: ${items.size}")
}

// Or if you need to notify other systems:
@Composable
fun GoodSideEffect(items: List<Item>) {
    val analytics = LocalAnalytics.current
    SideEffect {
        // Runs after successful composition, not during
        analytics.reportItemCount(items.size)
    }
    Text("Items: ${items.size}")
}
```

---

## 6. Scoped Recomposition

Extract frequently-changing content into small, focused composables. When state changes, only the smallest enclosing composable that reads that state recomposes.

### Bad: Entire screen recomposes

```kotlin
@Composable
fun CounterScreen() {
    var count by remember { mutableStateOf(0) }

    // BAD: the entire Column recomposes when count changes,
    // including ExpensiveHeader and ExpensiveFooter
    Column {
        ExpensiveHeader()
        Text("Count: $count")
        Button(onClick = { count++ }) {
            Text("Increment")
        }
        ExpensiveFooter()
    }
}
```

### Good: Only counter text recomposes

```kotlin
@Composable
fun CounterScreen() {
    var count by remember { mutableStateOf(0) }

    Column {
        ExpensiveHeader()
        CounterDisplay(count)
        Button(onClick = { count++ }) {
            Text("Increment")
        }
        ExpensiveFooter()
    }
}

@Composable
private fun CounterDisplay(count: Int) {
    // Only this composable recomposes when count changes
    Text("Count: $count")
}
```

### Pass only what is needed

```kotlin
// BAD: passes entire ViewModel, recomposes when any VM state changes
@Composable
fun UserAvatar(viewModel: ProfileViewModel) {
    val url = viewModel.avatarUrl
    AsyncImage(model = url, contentDescription = null)
}

// GOOD: passes only the data needed
@Composable
fun UserAvatar(avatarUrl: String) {
    AsyncImage(model = avatarUrl, contentDescription = null)
}
```

---

## 7. Pausable Composition

Pausable composition stabilized in Compose Runtime 1.9 (August 2025). The
runtime can **pause** a composition mid-frame and **resume** it in a subsequent
frame; lazy-layout prefetch uses this so the prefetch composition for off-screen
items can be interrupted whenever the current frame budget runs out and resumed
on the next idle slice. The semantic effect is that lazy-list scrolling frame
times stay in line with the traditional View system — no spikes when an
expensive item enters the prefetch window.

> **Status (Compose Foundation 1.10.6, 2026-03-25): opt-in only.** The flag
> `ComposeFoundationFlags.isPausableCompositionInPrefetchEnabled` was briefly
> flipped on by default in BOM 2025.12.00, but stability issues forced a
> rollback in Foundation **1.10.6** (carried into BOM **2026.04.01** / Compose
> **1.11.0** stable, 2026-04-22). It is now **default off**; opt in manually
> if you want the prefetch-time pausing behavior. See the release notes at
> https://developer.android.com/jetpack/androidx/releases/compose-foundation.

```kotlin
// Application.onCreate (or early in your Activity)
override fun onCreate() {
    super.onCreate()
    @OptIn(ExperimentalFoundationApi::class)
    ComposeFoundationFlags.isPausableCompositionInPrefetchEnabled = true
}
```

### Key behaviors

- Prevents jank by splitting heavy composition work across multiple frames.
- Particularly effective with `LazyColumn`/`LazyRow` prefetch -- items composed ahead of time can be paused if the frame budget runs out.
- Composables are paused at function boundaries; a single composable function always completes atomically.
- No code changes required -- this is a runtime optimization.

### Impact on lazy layouts

```kotlin
@Composable
fun LargeList(items: List<Item>) {
    LazyColumn {
        items(items, key = { it.id }) { item ->
            // Prefetched items can now be composed across frames
            // instead of blocking the current frame
            ComplexItemCard(item)
        }
    }
}
```

### Considerations

- `DisposableEffect` and `LaunchedEffect` only execute after a composable fully completes (not during a paused intermediate state).
- Composition locals are captured at pause time and restored on resume.
- If you observe unexpected behavior during heavy composition, verify you are on Compose BOM 2025.01.00 or later.

### Experimental new SlotTable / LinkBuffer Composer (1.11+)

Compose Runtime **1.11.0** (BOM 2026.04.01, April 2026) ships an experimental
rewrite of the composer's slot storage on top of a new **LinkBuffer**-backed
`SlotTable`. The internal data layout favors localized edits, so long-list
reordering recompositions are reported at **>2x** previous speed, with general
recomposition paths around **~10% faster**. The behavior is **off by default**
and gated by a runtime flag — flip it on early in process startup:

```kotlin
// Application.onCreate
@OptIn(ExperimentalComposeRuntimeApi::class)
ComposeRuntimeFlags.isLinkBufferComposerEnabled = true
```

This is **experimental**: the flag, the underlying `SlotTable` shape, and any
related public API may change or be renamed in future releases. Enable it for
benchmarking and opt-in performance work, not for unconditional production
rollout.

---

## 8. Build Configuration

Performance profiling must be done under realistic conditions. Debug builds are 5-10x slower due to disabled optimizations.

### Always benchmark in release mode

```kotlin
// app/build.gradle.kts
android {
    buildTypes {
        release {
            isMinifyEnabled = true
            isShrinkResources = true
            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro"
            )
        }
        // Create a benchmarkable variant for profiling
        create("benchmark") {
            initWith(buildTypes.getByName("release"))
            signingConfig = signingConfigs.getByName("debug")
            isDebuggable = false
            matchingFallbacks += listOf("release")
        }
    }
}
```

### Baseline Profiles for startup

```kotlin
// baselineprofile/build.gradle.kts
plugins {
    id("com.android.test")
    id("androidx.baselineprofile")
}

// BaselineProfileGenerator.kt
@RunWith(AndroidJUnit4::class)
class BaselineProfileGenerator {
    @get:Rule
    val rule = BaselineProfileRule()

    @Test
    fun generateBaselineProfile() {
        rule.collect(packageName = "com.example.app") {
            // Critical user journeys
            pressHome()
            startActivityAndWait()
            device.findObject(By.text("Home")).click()
            device.waitForIdle()
        }
    }
}
```

### Compose BOM for version alignment

```kotlin
// Ensures all Compose libraries use compatible versions
dependencies {
    val composeBom = platform("androidx.compose:compose-bom:2026.04.01")
    implementation(composeBom)
    androidTestImplementation(composeBom)

    implementation("androidx.compose.ui:ui")
    implementation("androidx.compose.material3:material3")
    implementation("androidx.compose.ui:ui-tooling-preview")
    debugImplementation("androidx.compose.ui:ui-tooling")
}
```

---

## 9. New Lint Checks (2025)

### @FrequentlyChangingValue

Warns when a rapidly-changing value (like scroll offset) is read directly during composition instead of being deferred.

```kotlin
// Triggers lint warning: "Frequently changing value read during composition"
@Composable
fun BadScrollHeader(scrollState: ScrollState) {
    @Suppress("FrequentlyChangingValue") // Only suppress if intentional
    val offset = scrollState.value // Lint warns here
    Text("Offset: $offset")
}
```

### @RememberInComposition

Catches constructor or factory calls inside composition that should be wrapped in `remember`.

```kotlin
@Composable
fun BadFormatter() {
    // Lint warns: "Constructor call in composition should be remembered"
    val formatter = SimpleDateFormat("yyyy-MM-dd", Locale.US)
    Text(formatter.format(Date()))
}

@Composable
fun GoodFormatter() {
    val formatter = remember {
        SimpleDateFormat("yyyy-MM-dd", Locale.US)
    }
    Text(formatter.format(Date()))
}
```

These lint checks integrate with Android Studio and CI pipelines. Enable them in `lint.xml`:

```xml
<lint>
    <issue id="FrequentlyChangingValue" severity="warning" />
    <issue id="RememberInComposition" severity="warning" />
</lint>
```

---

## 10. Modifier.onVisibilityChanged

Replaces the deprecated `onFirstVisible` API. Provides high-performance visibility tracking without triggering recomposition.

```kotlin
@Composable
fun TrackableCard(
    item: Item,
    analytics: Analytics,
) {
    Card(
        modifier = Modifier
            .fillMaxWidth()
            .onVisibilityChanged(
                threshold = VisibilityThreshold(
                    visiblePercentage = 0.5f, // 50% visible
                    stableDuration = 500.milliseconds,
                )
            ) { isVisible ->
                if (isVisible) {
                    analytics.trackImpression(item.id)
                }
            }
    ) {
        // Card content
        Text(item.title)
    }
}
```

### Key advantages over deprecated API

- Fires callback without triggering recomposition (operates at Layout phase).
- Configurable visibility threshold and duration.
- Works correctly with `LazyColumn`/`LazyRow` item recycling.
- Supports both "appeared" and "disappeared" events via the boolean parameter.

---

## Quick Reference: Optimization Decision Tree

```
Is the UI janking?
├── Yes → Profile in RELEASE mode first
│   ├── Composition is slow
│   │   ├── Defer state reads → use lambda modifiers (Section 2)
│   │   ├── Cache calculations → use remember (Section 3)
│   │   ├── Reduce recomposition scope → extract composables (Section 6)
│   │   └── Check for backwards writes (Section 5)
│   ├── Too many recompositions
│   │   ├── Use derivedStateOf for rapidly changing state (Section 4)
│   │   └── Verify lint checks are enabled (Section 9)
│   └── Startup is slow
│       └── Add Baseline Profiles (Section 8)
└── No → Don't prematurely optimize
```
