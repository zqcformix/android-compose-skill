---
source_url: https://developer.android.com/develop/ui/compose/side-effects
volatility: high
last_reviewed: 2026-04-30
compose_bom_verified: "2026.04.01"
---
# Jetpack Compose Side-Effects Reference

> Reference: https://developer.android.com/develop/ui/compose/side-effects

A **side-effect** is a change to app state that happens outside the scope of a composable
function. Composables should ideally be side-effect-free; when side-effects are necessary,
use the structured APIs below so they execute in a predictable, lifecycle-aware manner.

---

## 1. LaunchedEffect

Run a suspend function whose lifetime is tied to a point in the composition.
The coroutine starts when `LaunchedEffect` enters composition and is **cancelled**
when it leaves. If any **key** changes, the running coroutine is cancelled and relaunched.

```kotlin
@Composable
fun UserProfileScreen(userId: String) {
    var user by remember { mutableStateOf<User?>(null) }

    LaunchedEffect(userId) {               // restarts when userId changes
        user = repository.fetchUser(userId)
    }

    if (user != null) {
        UserContent(user!!)
    } else {
        LoadingIndicator()
    }
}
```

### Anti-pattern: LaunchedEffect(Unit) / LaunchedEffect(true)

Using a constant key means the effect **never restarts** and runs only once per
composition entry. This is valid for one-shot work (e.g., analytics fire-and-forget)
but is a code smell when the effect should react to changing inputs.

```kotlin
// BAD -- silently ignores future changes to query
LaunchedEffect(true) {
    val results = repository.search(query)   // query may change, effect won't rerun
    items = results
}

// GOOD -- restarts when query changes
LaunchedEffect(query) {
    val results = repository.search(query)
    items = results
}
```

---

## 2. rememberCoroutineScope

Obtain a `CoroutineScope` bound to the current composition point. Unlike
`LaunchedEffect`, the scope does **not** launch automatically -- you launch
coroutines explicitly from callbacks or event handlers.

```kotlin
@Composable
fun ScrollToTopButton(listState: LazyListState) {
    val scope = rememberCoroutineScope()

    Button(onClick = {
        scope.launch {
            listState.animateScrollToItem(0)
        }
    }) {
        Text("Scroll to top")
    }
}
```

Use `rememberCoroutineScope` when:
- You need to launch a coroutine in response to a **user event** (click, gesture).
- You need to **cancel** a coroutine manually.

Do **not** use it to replace `LaunchedEffect` for composition-driven work.

---

## 3. rememberUpdatedState

Capture the **latest** value of a parameter inside a long-running effect without
restarting that effect. Useful when a callback or value is passed into a
`LaunchedEffect` that should not be restarted every time the callback reference changes.

```kotlin
@Composable
fun SplashScreen(onTimeout: () -> Unit) {
    // Always points to the latest onTimeout, even if the parent recomposes
    val currentOnTimeout by rememberUpdatedState(onTimeout)

    LaunchedEffect(Unit) {   // runs only once
        delay(3_000)
        currentOnTimeout()   // calls the latest callback
    }
}
```

> Note: upstream now flags `LaunchedEffect(Unit)` / `LaunchedEffect(true)` as "as suspicious as a `while(true)` loop" -- verify the constant key is actually what you want.

Without `rememberUpdatedState`, if the parent recomposes with a new `onTimeout`
lambda, the `LaunchedEffect` would still close over the **stale** original reference
(because `Unit` key means it never restarts).

---

## 4. DisposableEffect

Run an effect that requires **cleanup** when it leaves composition or when its
keys change. The block **must** end with `onDispose { ... }`.

```kotlin
@Composable
fun LifecycleObserverEffect(
    lifecycleOwner: LifecycleOwner = LocalLifecycleOwner.current,
    onStart: () -> Unit,
    onStop: () -> Unit,
) {
    val currentOnStart by rememberUpdatedState(onStart)
    val currentOnStop by rememberUpdatedState(onStop)

    DisposableEffect(lifecycleOwner) {
        val observer = LifecycleEventObserver { _, event ->
            when (event) {
                Lifecycle.Event.ON_START -> currentOnStart()
                Lifecycle.Event.ON_STOP  -> currentOnStop()
                else -> {}
            }
        }
        lifecycleOwner.lifecycle.addObserver(observer)

        onDispose {
            lifecycleOwner.lifecycle.removeObserver(observer)
        }
    }
}
```

### Broadcast receiver example

```kotlin
@Composable
fun BatteryLevelEffect(onBatteryLevel: (Int) -> Unit) {
    val context = LocalContext.current
    val currentCallback by rememberUpdatedState(onBatteryLevel)

    DisposableEffect(Unit) {
        val receiver = object : BroadcastReceiver() {
            override fun onReceive(ctx: Context, intent: Intent) {
                val level = intent.getIntExtra(BatteryManager.EXTRA_LEVEL, -1)
                currentCallback(level)
            }
        }
        val filter = IntentFilter(Intent.ACTION_BATTERY_CHANGED)
        context.registerReceiver(receiver, filter)

        onDispose {
            context.unregisterReceiver(receiver)
        }
    }
}
```

---

## 5. SideEffect

Publish Compose state to **non-Compose** code after every **successful** recomposition.
There are no keys and no cleanup; it is the simplest effect handler.

```kotlin
@Composable
fun AnalyticsScreen(screenName: String, analytics: AnalyticsTracker) {
    SideEffect {
        // Runs after every successful recomposition
        analytics.setCurrentScreen(screenName)
    }

    // ... screen content
}
```

`SideEffect` is the right choice when you need to keep an external object in sync
with Compose state and the operation is **non-suspending** and needs **no cleanup**.

---

## 6. produceState

Convert non-Compose observable or suspend-based data into Compose `State<T>`.
Internally uses a `LaunchedEffect` to drive updates via `value = ...`.

```kotlin
@Composable
fun NetworkImage(url: String): State<Result<ImageBitmap>> {
    return produceState<Result<ImageBitmap>>(Result.Loading, url, imageRepository) {
        val image = imageRepository.load(url)
        value = if (image == null) Result.Error else Result.Success(image)
        awaitDispose { /* cleanup if needed */ }
    }
}
```

`produceState` is useful when you:
- Need to convert callback-based or Flow-based APIs into `State`.
- Want to keep the async logic colocated with the composable.

For `Flow` specifically, `collectAsStateWithLifecycle()` is often simpler.

---

## 7. derivedStateOf

Create a `State` whose value is **derived** from one or more other `State` objects.
Recomposition of readers only happens when the **derived result** itself changes, not
every time an input changes.

### Correct usage: frequency reduction

```kotlin
@Composable
fun ShowScrollToTopButton(listState: LazyListState) {
    // listState.firstVisibleItemIndex changes every frame during scroll,
    // but this boolean flips only twice (when crossing the threshold).
    val showButton by remember {
        derivedStateOf { listState.firstVisibleItemIndex > 0 }
    }

    AnimatedVisibility(visible = showButton) {
        ScrollToTopButton()
    }
}
```

### Anti-pattern: no frequency difference

```kotlin
// BAD -- derived value changes every time either input changes,
// so derivedStateOf adds overhead with no benefit.
val fullName by remember {
    derivedStateOf { "$firstName $lastName" }
}

// GOOD -- just compute directly
val fullName = "$firstName $lastName"
```

### Caveat: non-State variables as inputs

If the derivation depends on values that are **not** backed by `State` (e.g., a plain
composable parameter), those values must be passed as **keys** to `remember` so that
the `derivedStateOf` block is recreated when they change.

```kotlin
@Composable
fun FilteredList(searchQuery: String, items: List<Item>) {
    // searchQuery is a plain String parameter, not State<String>,
    // so it must be a key of remember.
    val filteredItems by remember(searchQuery) {
        derivedStateOf {
            items.filter { it.name.contains(searchQuery, ignoreCase = true) }
        }
    }

    LazyColumn {
        items(filteredItems) { item -> ItemRow(item) }
    }
}
```

---

## 8. snapshotFlow

Convert Compose `State<T>` reads into a **cold Flow** that emits when the read
state values change. `distinctUntilChanged` is built in -- only actual changes emit.

```kotlin
@Composable
fun LogScrollPosition(listState: LazyListState) {
    LaunchedEffect(listState) {
        snapshotFlow { listState.firstVisibleItemIndex }
            .collect { index ->
                Log.d("ScrollTracker", "First visible item: $index")
            }
    }
}
```

### Combining with Flow operators

Because `snapshotFlow` returns a standard `Flow`, you can apply `map`, `filter`,
`debounce`, `distinctUntilChanged`, and other operators.

```kotlin
@Composable
fun TrackSignificantScroll(listState: LazyListState) {
    LaunchedEffect(listState) {
        snapshotFlow { listState.firstVisibleItemIndex }
            .filter { it > 0 }
            .debounce(300)
            .collect { index ->
                analytics.logEvent("significant_scroll", mapOf("index" to index))
            }
    }
}
```

### SnapshotFlowManager (Experimental)

> An experimental `snapshotFlow(block, manager: SnapshotFlowManager)` overload (compose-runtime 1.11.0-alpha03, January 2026) lets multiple `snapshotFlow` instances share apply observers -- useful for performance when you have many concurrent flows from the same data source.

---

## 9. retain / RetainedEffect

`retain` and its companion APIs (Compose Runtime 1.10.0 stable, December 2025; fully covered by BOM 2026.04.01) persist values across composition exit, similar in spirit to a ViewModel-scoped value but tied to the composition's retention scope rather than a navigation entry.

| API | Signature | Purpose |
|-----|-----------|---------|
| `retain` | `retain(vararg keys: Any?, init: () -> T): T` | Survives leaving composition; recreated when any key changes |
| `RetainedEffect` | `@Composable RetainedEffect(vararg keys: Any?, block: suspend RetainScope.() -> Unit)` | Side-effect tied to retention lifecycle |
| `RetainObserver` | `onRetained()` / `onUnused()` | Observe lifecycle of retained values |
| `@DoNotRetain` | annotation | Mark types that must never be retained (anything holding a `Context`) |

```kotlin
@Composable
fun PlayerScreen(uri: Uri) {
    val context = LocalContext.current
    val player = retain(uri) {
        ExoPlayer.Builder(context).build().apply {
            setMediaItem(MediaItem.fromUri(uri))
            prepare()
        }
    }

    RetainedEffect(uri) {
        // cleanup runs only when the retained scope is torn down,
        // not on every recomposition exit
        onDispose { player.release() }
    }

    AndroidView(factory = { PlayerView(it).apply { this.player = player } })
}
```

---

## Summary Table

| API | Purpose | Key Rule |
|-----|---------|----------|
| `LaunchedEffect(keys)` | Run suspend functions tied to composition | Restarts when any key changes; cancel-aware |
| `rememberCoroutineScope()` | Launch coroutines from event handlers | Does not auto-launch; bound to composition |
| `rememberUpdatedState(value)` | Capture latest value without restarting effect | Use inside long-running effects for fresh refs |
| `DisposableEffect(keys)` | Effects that need cleanup | Must end with `onDispose { }` |
| `SideEffect` | Sync compose state to non-compose code | Runs after every successful recomposition |
| `produceState(initial, keys)` | Convert async/external data to `State<T>` | Prefer `collectAsStateWithLifecycle` for Flows |
| `derivedStateOf { }` | Reduce recomposition frequency via derivation | Only useful when output changes less often than input |
| `snapshotFlow { }` | Convert `State<T>` reads to cold Flow | `distinctUntilChanged` is built in; experimental `SnapshotFlowManager` overload (1.11.0-alpha03+) shares apply observers across flows |
| `retain` / `RetainedEffect` | Persists state across composition exit, ViewModel-like | Survives config change without serialization; does not survive process death |

---

## 10. Side-Effect Pitfalls in Lazy Lists

Because of lazy prefetch (the off-screen prefetch window controlled by `LazyLayoutCacheWindow`) and **pausable composition**, which is on by default since BOM 2025.12, list items may be composed before the user **actually sees** them. This means a `LaunchedEffect` / `DisposableEffect` placed inside an `items { ... }` block can fire **prematurely** while the item is "prefetched but not yet scrolled on screen", and may even fire and be disposed before the user ever scrolls to the item.

**Do not** use `LaunchedEffect` / `DisposableEffect` inside list items to express "actually visible" semantics, such as:

- Impression tracking (impression / view analytics)
- Video autoplay, ad timing
- "First-visible" animations, "start countdown", etc.

These behaviors should use `Modifier.onVisibilityChanged { isVisible -> ... }` instead, which is based on real geometric visibility callbacks and is not affected by prefetch or pause.

> **API deprecation (hard deprecation, BOM 2026.04)**: `Modifier.onFirstVisible` is deprecated; you **must** use `Modifier.onVisibilityChanged`. The latter fires both when the user first sees the item and when it leaves, so you can derive first-visible semantics yourself.

### Wrong: using LaunchedEffect for impression tracking

```kotlin
LazyColumn {
    items(articles, key = { it.id }) { article ->
        // BAD -- fires when the item is prefetched; the user may never see it
        LaunchedEffect(article.id) {
            analytics.logImpression(article.id)
        }
        ArticleRow(article)
    }
}
```

### Correct: use Modifier.onVisibilityChanged

```kotlin
LazyColumn {
    items(articles, key = { it.id }) { article ->
        ArticleRow(
            article = article,
            modifier = Modifier.onVisibilityChanged { isVisible ->
                if (isVisible) analytics.logImpression(article.id)
            },
        )
    }
}
```

General rule: side-effects inside list items — use `LaunchedEffect` / `DisposableEffect` only for **lifecycle-related** concerns (caching, subscriptions); always use `Modifier.onVisibilityChanged` for **visibility-related** concerns (impressions, playback, timers).

---

## Quick Decision Guide

```
Need to run a suspend function when composition starts?
  -> LaunchedEffect

Need to launch a coroutine from onClick / onGesture?
  -> rememberCoroutineScope

Need a fresh callback ref inside a long-running effect?
  -> rememberUpdatedState

Need to register/unregister a listener or observer?
  -> DisposableEffect

Need to push compose state to a non-compose object (no suspend, no cleanup)?
  -> SideEffect

Need to turn an async call into State<T>?
  -> produceState

Need to derive state and reduce recomposition frequency?
  -> derivedStateOf

Need to observe State<T> as a Flow with operators?
  -> snapshotFlow
```
