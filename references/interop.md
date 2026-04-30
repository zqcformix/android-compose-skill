---
source_url: https://developer.android.com/develop/ui/compose/migrate
volatility: medium
last_reviewed: 2026-04-30
compose_bom_verified: "2026.04.01"
---
# Compose Interop Reference

Reference: https://developer.android.com/develop/ui/compose/migrate

---

## 1. Compose in Views (Adding Compose to Existing App)

### ComposeView in XML Layout

```xml
<!-- fragment_profile.xml -->
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical">

    <TextView
        android:id="@+id/title"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content" />

    <androidx.compose.ui.platform.ComposeView
        android:id="@+id/compose_view"
        android:layout_width="match_parent"
        android:layout_height="wrap_content" />
</LinearLayout>
```

### setContent in Fragment

```kotlin
class ProfileFragment : Fragment(R.layout.fragment_profile) {
    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)

        val composeView = view.findViewById<ComposeView>(R.id.compose_view)
        composeView.apply {
            // Dispose when Fragment view lifecycle is destroyed
            setViewCompositionStrategy(
                ViewCompositionStrategy.DisposeOnViewTreeLifecycleDestroyed
            )
            setContent {
                AppTheme {
                    ProfileCard(name = "Alice", email = "alice@example.com")
                }
            }
        }
    }
}
```

### ViewCompositionStrategy Options

| Strategy | Use When |
|---|---|
| `DisposeOnViewTreeLifecycleDestroyed` | ComposeView is inside a Fragment (default recommendation) |
| `DisposeOnLifecycleDestroyed` | ComposeView lifecycle is tied to an Activity |
| `DisposeOnDetachedFromWindowOrReleasedFromPool` | ComposeView is used in a RecyclerView item |

### setContent in Activity (No XML)

```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            AppTheme {
                MainScreen()
            }
        }
    }
}
```

---

## 2. Views in Compose (AndroidView)

Use `AndroidView` to embed traditional Android Views inside a Composable.

```kotlin
@Composable
fun LegacyMapView(modifier: Modifier = Modifier) {
    var mapView by remember { mutableStateOf<MapView?>(null) }

    AndroidView(
        modifier = modifier.fillMaxSize(),
        factory = { context ->
            // Called once to create the View
            MapView(context).apply {
                onCreate(Bundle())
                mapView = this
            }
        },
        update = { view ->
            // Called on every recomposition - update view state here
            view.getMapAsync { map ->
                map.moveCamera(CameraUpdateFactory.zoomTo(15f))
            }
        },
        onRelease = { view ->
            // Cleanup when removed from composition
            view.onDestroy()
        }
    )
}
```

### Embedding an AdView

```kotlin
@Composable
fun BannerAd(adUnitId: String, modifier: Modifier = Modifier) {
    AndroidView(
        modifier = modifier.fillMaxWidth(),
        factory = { context ->
            AdView(context).apply {
                setAdSize(AdSize.BANNER)
                this.adUnitId = adUnitId
                loadAd(AdRequest.Builder().build())
            }
        }
    )
}
```

---

## 3. AndroidViewBinding

Inflate an existing XML layout via ViewBinding inside Compose.

```kotlin
@Composable
fun LegacyPlayerView(videoUrl: String, modifier: Modifier = Modifier) {
    AndroidViewBinding(
        factory = PlayerViewBinding::inflate,
        modifier = modifier,
        update = {
            // 'this' is the binding instance
            playerView.player = ExoPlayer.Builder(playerView.context).build().apply {
                setMediaItem(MediaItem.fromUri(videoUrl))
                prepare()
            }
        }
    )
}
```

Requires the ViewBinding build feature enabled:

```kotlin
// build.gradle.kts
android {
    buildFeatures {
        viewBinding = true
    }
}
```

---

## 4. RecyclerView to LazyColumn Migration

### Before: RecyclerView + Adapter

```kotlin
class TaskAdapter(private val items: List<Task>) :
    RecyclerView.Adapter<TaskAdapter.TaskViewHolder>() {

    class TaskViewHolder(val binding: ItemTaskBinding) :
        RecyclerView.ViewHolder(binding.root)

    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int) =
        TaskViewHolder(ItemTaskBinding.inflate(LayoutInflater.from(parent.context), parent, false))

    override fun onBindViewHolder(holder: TaskViewHolder, position: Int) {
        holder.binding.title.text = items[position].title
    }

    override fun getItemCount() = items.size
}
```

### After: LazyColumn

```kotlin
@Composable
fun TaskList(tasks: List<Task>, modifier: Modifier = Modifier) {
    LazyColumn(modifier = modifier) {
        items(
            items = tasks,
            key = { task -> task.id }  // Stable key for item reuse
        ) { task ->
            TaskItem(task = task)
        }
    }
}

@Composable
private fun TaskItem(task: Task, modifier: Modifier = Modifier) {
    Row(modifier = modifier.fillMaxWidth().padding(16.dp)) {
        Text(text = task.title, style = MaterialTheme.typography.bodyLarge)
    }
}
```

### Migration Steps

1. Replace `RecyclerView` in XML with `ComposeView` (or move to fully Compose screen).
2. Map each `ViewHolder` layout to a `@Composable` function.
3. Replace `Adapter.getItemCount` / `onBindViewHolder` with `items {}` DSL.
4. Map `DiffUtil` item IDs to `key` parameter in `items()`.
5. Replace `ItemDecoration` with `Modifier.padding` or `Spacer`.
6. Replace `LayoutManager` choice: `LazyColumn` (vertical), `LazyRow` (horizontal), `LazyVerticalGrid` (grid).

---

## 5. Theme Interop

Bridge existing Material XML themes into Compose using the MDC adapters.

```kotlin
// build.gradle.kts
dependencies {
    // Material 2
    implementation("com.google.accompanist:accompanist-themeadapter-material:<version>")
    // Material 3
    implementation("com.google.accompanist:accompanist-themeadapter-material3:<version>")
}
```

### Usage

```kotlin
// Wraps the existing XML theme so Compose reads its colors/typography/shapes
@Composable
fun AppThemeBridge(content: @Composable () -> Unit) {
    Mdc3Theme {
        // Inside here, MaterialTheme.colorScheme / typography / shapes
        // are derived from the AppCompat XML theme
        content()
    }
}

// In Fragment
composeView.setContent {
    AppThemeBridge {
        ProfileCard(name = "Alice")
    }
}
```

For fully new apps, define the theme directly in Compose rather than bridging.

---

## 6. State Interop

### LiveData

```kotlin
// build.gradle.kts
dependencies {
    implementation("androidx.compose.runtime:runtime-livedata")
}
```

```kotlin
@Composable
fun UserScreen(viewModel: UserViewModel) {
    val user by viewModel.user.observeAsState(initial = null)

    user?.let {
        Text(text = it.name)
    }
}
```

### StateFlow (Recommended)

```kotlin
@Composable
fun UserScreen(viewModel: UserViewModel) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()

    when (uiState) {
        is UiState.Loading -> CircularProgressIndicator()
        is UiState.Success -> UserCard((uiState as UiState.Success).user)
        is UiState.Error -> ErrorBanner((uiState as UiState.Error).message)
    }
}
```

`collectAsStateWithLifecycle()` is lifecycle-aware and stops collection when the UI is not visible. Requires:

```kotlin
dependencies {
    implementation("androidx.lifecycle:lifecycle-runtime-compose")
}
```

### RxJava

```kotlin
dependencies {
    implementation("androidx.compose.runtime:runtime-rxjava3")
}
```

```kotlin
@Composable
fun SearchResults(viewModel: SearchViewModel) {
    val results by viewModel.resultsObservable.subscribeAsState(initial = emptyList())
    LazyColumn {
        items(results) { item -> ResultRow(item) }
    }
}
```

---

## 7. Navigation Interop

### Mixing Fragment and Compose Destinations

```kotlin
// nav_graph.xml
<navigation app:startDestination="@id/homeFragment">
    <fragment
        android:id="@+id/homeFragment"
        android:name="com.example.HomeFragment" />
    <fragment
        android:id="@+id/settingsFragment"
        android:name="com.example.SettingsComposeFragment" />
</navigation>
```

```kotlin
class SettingsComposeFragment : Fragment() {
    override fun onCreateView(
        inflater: LayoutInflater, container: ViewGroup?, savedInstanceState: Bundle?
    ): View = ComposeView(requireContext()).apply {
        setViewCompositionStrategy(ViewCompositionStrategy.DisposeOnViewTreeLifecycleDestroyed)
        setContent {
            AppTheme { SettingsScreen() }
        }
    }
}
```

### Navigating from Compose to Fragment Destinations

```kotlin
@Composable
fun HomeScreen(navController: NavController) {
    Button(onClick = { navController.navigate(R.id.settingsFragment) }) {
        Text("Open Settings")
    }
}
```

---

## 8. Testing Interop

### Compose + Espresso Co-existence

```kotlin
@RunWith(AndroidJUnit4::class)
class MixedUiTest {

    @get:Rule
    val composeTestRule = createAndroidComposeRule<MainActivity>()

    @Test
    fun testComposeButton_updatesLegacyTextView() {
        // Interact with Compose UI
        composeTestRule.onNodeWithText("Submit").performClick()

        // Verify legacy View with Espresso
        onView(withId(R.id.status_text))
            .check(matches(withText("Submitted")))
    }

    @Test
    fun testLegacyInput_updatesComposeDisplay() {
        // Type in legacy EditText
        onView(withId(R.id.name_input)).perform(typeText("Alice"))

        // Verify Compose text updates
        composeTestRule.onNodeWithText("Hello, Alice").assertIsDisplayed()
    }
}
```

---

## 9. Migration Strategy

### Bottom-Up Approach (Recommended)

1. **Leaf components first**: Buttons, cards, list items -- small UI with no child Views.
2. **Container screens next**: Replace Fragment layouts with Compose, keeping ViewModel unchanged.
3. **Navigation last**: Move from NavHostFragment to Compose Navigation once most screens are Compose.

### Practical Roadmap

| Phase | Action |
|---|---|
| Setup | Add Compose dependencies, enable `compose = true` in build config |
| Theme bridge | Add `Mdc3Theme` wrapper so Compose inherits XML theme |
| New features | Build all new screens in Compose from the start |
| Leaf migration | Convert shared components (buttons, dialogs, cards) to Composables |
| Screen migration | Replace Fragment XML layouts with `ComposeView` or full Compose screens |
| Navigation migration | Replace `NavHostFragment` with Compose `NavHost` |
| Cleanup | Remove unused XML layouts, adapters, ViewBinding references |

### Shared UI Library

For large apps with multiple modules, create a shared Compose UI module:

```
:core:ui          // Compose theme, shared components
:feature:home     // Compose screen
:feature:profile  // Still Fragment-based, uses ComposeView for new parts
```

This lets teams migrate at their own pace while sharing a consistent Compose design system.
