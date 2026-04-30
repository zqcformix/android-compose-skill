---
source_url: https://developer.android.com/develop/ui/compose/state
volatility: high
last_reviewed: 2026-04-30
compose_bom_verified: "2026.04.01"
---
# Compose State Management

Reference: https://developer.android.com/develop/ui/compose/state

---

## 1. State Hoisting Pattern

### Three Rules

1. **Lowest common parent** -- hoist state to the lowest composable that reads it.
2. **Highest writer** -- hoist at least as high as the highest composable that writes it.
3. **Co-hoist related states** -- if two states change in response to the same event, hoist them together.

### Stateless + Stateful Wrapper

State hoisting is not tied to any specific control. The example below uses `Slider` to demonstrate the pattern -- simply hoist the `Float` value and the callback upward:

```kotlin
// Stateless -- receives state and events via parameters
@Composable
fun TemperatureSlider(
    value: Float,
    onValueChange: (Float) -> Unit,
    modifier: Modifier = Modifier,
) {
    Slider(
        value = value,
        onValueChange = onValueChange,
        valueRange = -20f..40f,
        modifier = modifier,
    )
}

// Stateful wrapper -- owns state, delegates to stateless version
@Composable
fun TemperatureSlider(modifier: Modifier = Modifier) {
    var temp by rememberSaveable { mutableFloatStateOf(20f) }
    TemperatureSlider(
        value = temp,
        onValueChange = { temp = it },
        modifier = modifier,
    )
}
```

The stateless overload is reusable, previewable, and testable. The stateful overload is a convenience for callers that do not need to control the state.

> Note: when demonstrating state hoisting, **do not** swap the variable for `TextFieldState` -- `TextFieldState` is itself a state holder. The correct approach is to pass the `TextFieldState` instance down as a parameter (see the `SearchBarState` example in section 3) rather than hoisting its inner text out.

---

## 2. remember vs rememberSaveable vs retain()

### remember

Survives **recomposition only**. Lost on configuration change or process death.

```kotlin
@Composable
fun Counter() {
    var count by remember { mutableIntStateOf(0) }
    Button(onClick = { count++ }) { Text("Count: $count") }
}
```

### rememberSaveable

Survives **configuration changes** and **process death** by writing to the `Bundle`. The value must be Bundle-compatible (primitives, Parcelable, Serializable) or use a custom `Saver`.

```kotlin
@Composable
fun SearchBar(initialQuery: String = "") {
    // Official saver bundled with TextFieldState -- preserves text + selection
    val state = rememberSaveable(saver = TextFieldState.Saver) {
        TextFieldState(initialQuery)
    }
    TextField(state = state)
}
```

### retain() (Compose BOM 2025.12+)

A new primitive introduced in Compose Runtime 1.10.0 stable (Compose BOM 2025.12.00, December 2025). It **sits between `remember` and `rememberSaveable`**:

- More persistent than `remember` -- survives **configuration changes** (rotation, font size, light/dark mode toggle).
- More forgiving than `rememberSaveable` -- **no serialization required**, so it can retain `Flow`, `Channel`, lambda closures, large `Bitmap`s, `ExoPlayer`, and other **non-Bundle-compatible** objects without a custom `Saver`.
- Does not survive process death (same as `remember`); restore from a serializable data source on rebuild.

Typical use cases: caching expensive `StateFlow` collectors, reusing `Flow` pipelines across configuration changes, decoded large `Bitmap`s, long-lived lambda references.

```kotlin
@Composable
fun ThumbnailPipeline(uri: Uri) {
    // Reuse the same Flow across config changes; avoid resubscribing upstream
    val frames: Flow<Bitmap> = retain(uri) {
        decodeFramesAsFlow(uri).shareIn(/* ... */)
    }
    val frame by frames.collectAsStateWithLifecycle(initialValue = null)
    frame?.let { Image(bitmap = it.asImageBitmap(), contentDescription = null) }
}
```

> Import path: `androidx.compose.runtime.retain.retain` (the sub-package is named `retain`).
>
> Dependency: requires the **separate** artifact `androidx.compose.runtime:runtime-retain` (not part of the main `runtime` artifact), available since Compose Runtime **1.10** (BOM **2025.12.00**).
>
> The API is still experimental; call sites need `@OptIn(ExperimentalComposeRuntimeApi::class)`.
>
> References: [state-lifespans](https://developer.android.com/develop/ui/compose/state-lifespans), [Compose December '25 blog](https://developer.android.com/blog/posts/whats-new-in-the-jetpack-compose-december-release).

The `ExoPlayer` example below still applies; resources like player / view instances should be paired with `DisposableEffect` for proper release:

```kotlin
@Composable
fun VideoScreen(uri: Uri) {
    val context = LocalContext.current
    val player = retain { ExoPlayer.Builder(context).build() }

    DisposableEffect(Unit) {
        player.setMediaItem(MediaItem.fromUri(uri))
        player.prepare()
        onDispose { player.release() }
    }

    AndroidView(factory = { PlayerView(it).apply { this.player = player } })
}
```

### RetainedEffect (Compose Runtime 1.10, September 2025)

A side-effect API tied to the retention lifecycle. Like `DisposableEffect`, but `onDispose` runs only when the retained scope is torn down (not on every recomposition exit).

Import: `androidx.compose.runtime.retain.RetainedEffect` (same artifact `androidx.compose.runtime:runtime-retain`). Currently experimental; requires `@OptIn(ExperimentalComposeRuntimeApi::class)`.

```kotlin
val controller = retain(userId) {
    RetainedEffect(userId) {
        val c = openController(userId)
        onDispose { c.close() }
    }
    openController(userId)
}
```

### @DoNotRetain (Compose Runtime 1.10, August 2025)

Annotation for types that must not be retained -- typically anything holding a `Context`, `Activity`, or `View` reference. The compiler/runtime warns when such a type appears in a `retain` block.

Import: `androidx.compose.runtime.retain.DoNotRetain` (same artifact `androidx.compose.runtime:runtime-retain`). Currently experimental; requires `@OptIn(ExperimentalComposeRuntimeApi::class)`.

```kotlin
@DoNotRetain
class LeakProneController(val context: Context)
```

### Comparison Table

| Feature | `remember` | `rememberSaveable` | `retain()` |
|---|---|---|---|
| Survives recomposition | Yes | Yes | Yes |
| Survives config change | No | Yes | Yes |
| Survives process death | No | Yes | No |
| Serialization required | No | Yes (Bundle) | No |
| Best for | Cheap, transient UI state | Primitives, small data | Non-serializable objects |

### Custom Savers

#### @Parcelize

```kotlin
@Parcelize
data class City(val name: String, val country: String) : Parcelable

@Composable
fun CityPicker() {
    var city by rememberSaveable { mutableStateOf(City("Tokyo", "JP")) }
    // city automatically saved/restored via Parcelable
}
```

#### mapSaver

```kotlin
data class Author(val name: String, val bookCount: Int)

val AuthorSaver = mapSaver(
    save = { mapOf("name" to it.name, "bookCount" to it.bookCount) },
    restore = { Author(it["name"] as String, it["bookCount"] as Int) },
)

@Composable
fun AuthorCard() {
    var author by rememberSaveable(stateSaver = AuthorSaver) {
        mutableStateOf(Author("Kafka", 6))
    }
}
```

#### listSaver

```kotlin
val AuthorListSaver = listSaver<Author, Any>(
    save = { listOf(it.name, it.bookCount) },
    restore = { Author(it[0] as String, it[1] as Int) },
)

@Composable
fun AuthorCard() {
    var author by rememberSaveable(stateSaver = AuthorListSaver) {
        mutableStateOf(Author("Kafka", 6))
    }
}
```

---

## 3. State Holders vs ViewModel

### Plain State Holder (UI Logic)

Use for UI-specific logic that does not need to survive configuration changes independently. Annotate with `@Stable` so Compose can skip recomposition when the reference is unchanged.

```kotlin
@Stable
class SearchBarState(
    initialQuery: String = "",
    initialExpanded: Boolean = false,
) {
    // Hold a TextFieldState directly -- it already exposes mutable, observable text.
    val queryState: TextFieldState = TextFieldState(initialQuery)

    var expanded by mutableStateOf(initialExpanded)
        private set

    fun expand() { expanded = true }
    fun collapse() {
        expanded = false
        queryState.clearText()
    }
}

@Composable
fun rememberSearchBarState(
    initialQuery: String = "",
    initialExpanded: Boolean = false,
): SearchBarState = remember {
    SearchBarState(initialQuery, initialExpanded)
}

@Composable
fun SearchBar(state: SearchBarState = rememberSearchBarState()) {
    AnimatedVisibility(visible = state.expanded) {
        TextField(state = state.queryState)
    }
}
```

### ViewModel (Business Logic)

Use when you need to access repositories, data layers, or survive configuration changes with heavy data.

```kotlin
class SearchViewModel(
    private val repo: ArticleRepository,
) : ViewModel() {
    private val _query = MutableStateFlow("")
    val query: StateFlow<String> = _query.asStateFlow()

    val results: StateFlow<List<Article>> = _query
        .debounce(300)
        .flatMapLatest { repo.search(it) }
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), emptyList())

    fun onQueryChange(new: String) { _query.value = new }
}
```

### When to Use Which

| Concern | Plain State Holder | ViewModel |
|---|---|---|
| UI animations, expand/collapse | Preferred | Overkill |
| Form field validation | Preferred | -- |
| Network / database calls | -- | Preferred |
| Survives config change | Only with `rememberSaveable` / `retain()` | Yes (scoped to nav graph) |
| Testable without Android | Yes | Yes (with Dispatchers.Main override) |
| Multiple composables share state | Hoist or pass holder | Inject via `hiltViewModel()` |

**Rule of thumb**: if the logic touches only UI elements, use a state holder. If it touches data/domain layers or needs `viewModelScope`, use a ViewModel.

---

## 4. collectAsStateWithLifecycle vs collectAsState

### collectAsStateWithLifecycle (Android-Only)

Stops collecting when the lifecycle falls below `Lifecycle.State.STARTED` (default). Conserves resources by cancelling upstream work when the app is in the background.

```kotlin
@Composable
fun ArticleListScreen(viewModel: SearchViewModel = hiltViewModel()) {
    val results by viewModel.results.collectAsStateWithLifecycle()

    LazyColumn {
        items(results, key = { it.id }) { article ->
            ArticleRow(article)
        }
    }
}
```

### collectAsState (Multiplatform)

Continues collecting even when the app is in the background. Use for Compose Multiplatform targets (Desktop, iOS, Web) where `Lifecycle` is unavailable.

```kotlin
// Multiplatform-safe
val results by viewModel.results.collectAsState()
```

### Comparison Table

| Feature | `collectAsStateWithLifecycle` | `collectAsState` |
|---|---|---|
| Stops in background | Yes (below STARTED) | No |
| Conserves resources | Yes | No |
| Multiplatform | No (Android only) | Yes |
| Dependency | `androidx.lifecycle:lifecycle-runtime-compose` | Compose runtime (built-in) |

### Correct Usage Pattern

```kotlin
@Composable
fun ProfileScreen(viewModel: ProfileViewModel = hiltViewModel()) {
    // Preferred on Android -- lifecycle-aware
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()

    // For one-shot state that never updates in background, collectAsState is fine
    val staticConfig by viewModel.config.collectAsState()

    when (uiState) {
        is UiState.Loading -> CircularProgressIndicator()
        is UiState.Success -> ProfileContent((uiState as UiState.Success).data)
        is UiState.Error -> ErrorMessage((uiState as UiState.Error).message)
    }
}
```

---

## 5. Observable State Types

### Primitives and Collections

```kotlin
// Single values
var name by mutableStateOf("")                  // String, general objects
var count by mutableIntStateOf(0)               // Avoids boxing for Int
var price by mutableFloatStateOf(0f)            // Avoids boxing for Float
var enabled by mutableStateOf(false)            // Boolean

// Observable collections
val items = mutableStateListOf<TodoItem>()      // Triggers on add/remove/set
val metadata = mutableStateMapOf<String, Any>() // Triggers on put/remove
```

> Since Compose Runtime 1.9.0-beta01 (June 2025), `SnapshotStateList` and `SnapshotStateSet` implement `Parcelable` on Android -- you can use them directly inside `rememberSaveable { ... }` without a custom `Saver`:
>
> ```kotlin
> val items = rememberSaveable { mutableStateListOf<String>() }
> ```
>
> `SnapshotStateMap` does **not** implement `Parcelable`; for maps inside `rememberSaveable`, supply a `mapSaver` or convert to a `List<Pair<K, V>>`.

### Anti-pattern: Non-Observable Mutable Objects

```kotlin
// BAD -- Compose never sees mutations
var items by mutableStateOf(ArrayList<String>())
items.add("new")  // No recomposition -- ArrayList.add is invisible to Compose

// GOOD -- replace the whole list so the State sees a new reference
var items by mutableStateOf(listOf<String>())
items = items + "new"

// GOOD -- use an observable collection
val items = mutableStateListOf<String>()
items.add("new")  // Recomposition triggered
```

---

## 6. State Restoration Patterns

### rememberSaveable with @Parcelize

```kotlin
@Parcelize
data class FilterState(
    val category: String,
    val minPrice: Int,
    val maxPrice: Int,
) : Parcelable

@Composable
fun FilterSheet() {
    var filter by rememberSaveable {
        mutableStateOf(FilterState("all", 0, 1000))
    }

    Slider(
        value = filter.minPrice.toFloat(),
        onValueChange = { filter = filter.copy(minPrice = it.toInt()) },
        valueRange = 0f..1000f,
    )
}
```

### mapSaver for Non-Parcelable Classes

```kotlin
data class EditorState(val text: String, val cursorPos: Int, val isDirty: Boolean)

val EditorStateSaver = mapSaver(
    save = {
        mapOf(
            "text" to it.text,
            "cursorPos" to it.cursorPos,
            "isDirty" to it.isDirty,
        )
    },
    restore = {
        EditorState(
            text = it["text"] as String,
            cursorPos = it["cursorPos"] as Int,
            isDirty = it["isDirty"] as Boolean,
        )
    },
)

@Composable
fun NoteEditor() {
    var state by rememberSaveable(stateSaver = EditorStateSaver) {
        mutableStateOf(EditorState("", 0, false))
    }
}
```

### listSaver for Ordered Data

```kotlin
data class Coordinates(val lat: Double, val lng: Double)

val CoordinatesSaver = listSaver<Coordinates, Double>(
    save = { listOf(it.lat, it.lng) },
    restore = { Coordinates(it[0], it[1]) },
)

@Composable
fun MapPin() {
    var coords by rememberSaveable(stateSaver = CoordinatesSaver) {
        mutableStateOf(Coordinates(35.6762, 139.6503))
    }
}
```
