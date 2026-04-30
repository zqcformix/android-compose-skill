---
source_url: https://developer.android.com/guide/navigation
volatility: medium
last_reviewed: 2026-04-30
compose_bom_verified: "2026.04.01"
---
# Navigation 3

Compose-first navigation library. **Navigation 3 1.1.0 stable was released on 2026-04-08** (1.0 shipped on 2025-11-19, with 1.1 building on it) and is production-ready. The developer owns
the back stack as a `SnapshotStateList<T>` and navigates by adding or removing
items from that list. No generated code, no XML graphs.

**1.1 highlights:**
- Cross-scene shared elements: `SharedTransitionScope` can be passed into `NavDisplay` and combined with `SharedTransitionLayout` to drive shared-element animations across scenes.
- `SceneDecoratorStrategy`: a decorator strategy split out from `SceneStrategy`.
- MetadataKey DSL plus built-in `NavMetadataKeys.{EnterTransitionKey, ExitTransitionKey, DialogKey}`: declare entry metadata in a type-safe way.
- `OverlayScene.onRemoved` suspend callback.

Release announcement: https://android-developers.googleblog.com/2025/11/jetpack-navigation-3-is-stable.html
Developer docs: https://developer.android.com/guide/navigation/navigation-3
Release notes: https://developer.android.com/jetpack/androidx/releases/navigation3

---

## Migration Positioning (Official Stance)

- Jetpack **Navigation 2 / Navigation Compose is not hard-deprecated**; existing projects can continue to use it and will continue to receive maintenance.
- Google's official guidance: **projects already using Navigation Compose should consider migrating to Nav3** to gain a Compose-first API, serializable routes, and explicit back-stack control.
- **Prefer Nav3 for new projects.** The NavHost + NavController + route-string path is no longer recommended when starting a new project.
- Migration guide: https://developer.android.com/guide/navigation/navigation-3/migration-guide

---

## Setup

```kotlin
// build.gradle.kts (module)
dependencies {
    implementation("androidx.navigation3:navigation3:1.0.0")
    implementation("androidx.navigation3:navigation3-runtime:1.0.0")

    // Optional: Hilt integration
    implementation("androidx.navigation3:navigation3-hilt:1.0.0")
}
```

---

## Defining Routes

Routes are `@Serializable` classes or objects that implement `NavKey`.
The serialization enables type-safe, automatically-persistent back stacks.

```kotlin
import androidx.navigation3.runtime.NavKey
import kotlinx.serialization.Serializable

@Serializable
data object Home : NavKey

@Serializable
data class Profile(val id: String) : NavKey

@Serializable
data object Settings : NavKey

@Serializable
data class EditProfile(val id: String) : NavKey

@Serializable
data object Login : NavKey
```

---

## Core Pattern: NavDisplay

`NavDisplay` reads the back stack and resolves each key to a composable entry.
Decorators add saved-state and ViewModel scoping automatically.

```kotlin
import androidx.compose.runtime.Composable
import androidx.navigation3.NavDisplay
import androidx.navigation3.entryProvider
import androidx.navigation3.runtime.entry
import androidx.navigation3.runtime.rememberNavBackStack
import androidx.navigation3.SavedStateNavEntryDecorator
import androidx.navigation3.ViewModelStoreNavEntryDecorator

@Composable
fun AppNavigation() {
    val backStack = rememberNavBackStack(startKey = Home)

    NavDisplay(
        backStack = backStack,
        entryDecorators = listOf(
            SavedStateNavEntryDecorator,
            ViewModelStoreNavEntryDecorator,
        ),
        entryProvider = entryProvider {
            entry<Home> {
                HomeScreen(
                    onOpenProfile = { id -> backStack.add(Profile(id)) },
                    onOpenSettings = { backStack.add(Settings) },
                )
            }

            entry<Profile> { key ->
                ProfileScreen(
                    id = key.id,
                    onEdit = { backStack.add(EditProfile(key.id)) },
                    onBack = { backStack.removeLastOrNull() },
                )
            }

            entry<Settings> {
                SettingsScreen(
                    onBack = { backStack.removeLastOrNull() },
                )
            }

            entry<EditProfile> { key ->
                EditProfileScreen(
                    id = key.id,
                    onBack = { backStack.removeLastOrNull() },
                )
            }
        },
    )
}
```

---

## Navigation Actions

Navigate by mutating the back stack list directly.

```kotlin
// Navigate forward
backStack.add(Profile("42"))

// Pop current destination
backStack.removeLastOrNull()

// Pop to a specific destination (remove everything above it)
while (backStack.lastOrNull() !is Home) {
    backStack.removeLastOrNull()
}

// Replace current destination
backStack.removeLastOrNull()
backStack.add(Settings)

// Conditional navigation (e.g., auth gate)
val isLoggedIn = authState.isLoggedIn
if (isLoggedIn) {
    backStack.add(Profile("me"))
} else {
    backStack.add(Login)
}
```

---

## Deep Links

Handle incoming intents by pushing the appropriate keys onto the back stack.

```kotlin
@Composable
fun AppNavigation(deepLinkIntent: Intent? = null) {
    val backStack = rememberNavBackStack(startKey = Home)

    LaunchedEffect(deepLinkIntent) {
        deepLinkIntent?.data?.let { uri ->
            when {
                uri.pathSegments.firstOrNull() == "profile" -> {
                    val id = uri.pathSegments.getOrNull(1) ?: return@let
                    backStack.add(Profile(id))
                }
                uri.pathSegments.firstOrNull() == "settings" -> {
                    backStack.add(Settings)
                }
            }
        }
    }

    NavDisplay(
        backStack = backStack,
        entryDecorators = listOf(
            SavedStateNavEntryDecorator,
            ViewModelStoreNavEntryDecorator,
        ),
        entryProvider = entryProvider {
            // ... entries as above
        },
    )
}
```

---

## Multiple Back Stacks

Maintain one list per top-level destination to preserve state when switching tabs.

```kotlin
import androidx.compose.material3.NavigationBar
import androidx.compose.material3.NavigationBarItem

@Serializable
data object Feed : NavKey

@Serializable
data object Search : NavKey

@Serializable
data object Account : NavKey

enum class TopLevel(val startKey: NavKey) {
    FEED(Feed),
    SEARCH(Search),
    ACCOUNT(Account),
}

@Composable
fun MainScreen() {
    var currentTab by remember { mutableStateOf(TopLevel.FEED) }

    val stacks = remember {
        TopLevel.entries.associateWith { tab ->
            mutableStateListOf<NavKey>(tab.startKey)
        }
    }

    val activeStack = stacks.getValue(currentTab)

    Scaffold(
        bottomBar = {
            NavigationBar {
                TopLevel.entries.forEach { tab ->
                    NavigationBarItem(
                        selected = currentTab == tab,
                        onClick = {
                            if (currentTab == tab) {
                                // Reset to start when re-selecting the active tab
                                val stack = stacks.getValue(tab)
                                while (stack.size > 1) stack.removeLastOrNull()
                            } else {
                                currentTab = tab
                            }
                        },
                        icon = { /* tab icon */ },
                        label = { Text(tab.name) },
                    )
                }
            }
        },
    ) { innerPadding ->
        Box(Modifier.padding(innerPadding)) {
            NavDisplay(
                backStack = activeStack,
                entryDecorators = listOf(
                    SavedStateNavEntryDecorator,
                    ViewModelStoreNavEntryDecorator,
                ),
                entryProvider = entryProvider {
                    entry<Feed> { FeedScreen(onOpenItem = { activeStack.add(it) }) }
                    entry<Search> { SearchScreen() }
                    entry<Account> { AccountScreen() }
                    // ... detail entries shared across tabs
                },
            )
        }
    }
}
```

---

## Scenes

Scenes control how entries are rendered: as full-screen, dialog, bottom sheet,
or adaptive list-detail. As of 1.1, `NavDisplay` / `rememberSceneState` accept a **`List<SceneStrategy>`** parameter; the old `SceneStrategy.then(other)` infix form is **deprecated** — use `listOf(strategyA, strategyB)` instead.

### Dialog Scene

```kotlin
import androidx.navigation3.DialogSceneStrategy

@Serializable
data class ConfirmDelete(val itemId: String) : NavKey

NavDisplay(
    backStack = backStack,
    sceneStrategy = listOf(DialogSceneStrategy, DefaultSceneStrategy),
    entryDecorators = listOf(SavedStateNavEntryDecorator),
    entryProvider = entryProvider {
        entry<ConfirmDelete>(
            metadata = DialogSceneStrategy.dialog,
        ) { key ->
            AlertDialog(
                onDismissRequest = { backStack.removeLastOrNull() },
                title = { Text("Delete?") },
                confirmButton = {
                    TextButton(onClick = {
                        deleteItem(key.itemId)
                        backStack.removeLastOrNull()
                    }) { Text("Delete") }
                },
                dismissButton = {
                    TextButton(onClick = { backStack.removeLastOrNull() }) {
                        Text("Cancel")
                    }
                },
            )
        }
    },
)
```

### List-Detail Scene (Adaptive)

```kotlin
import androidx.navigation3.ListDetailSceneStrategy
import androidx.compose.material3.adaptive.currentWindowAdaptiveInfo

@Serializable
data object ItemList : NavKey

@Serializable
data class ItemDetail(val id: String) : NavKey

NavDisplay(
    backStack = backStack,
    sceneStrategy = listOf(
        ListDetailSceneStrategy(
            windowAdaptiveInfo = currentWindowAdaptiveInfo(),
        ),
        DefaultSceneStrategy,
    ),
    entryDecorators = listOf(
        SavedStateNavEntryDecorator,
        ViewModelStoreNavEntryDecorator,
    ),
    entryProvider = entryProvider {
        entry<ItemList>(
            metadata = ListDetailSceneStrategy.listPane,
        ) {
            ItemListPane(onItemClick = { id -> backStack.add(ItemDetail(id)) })
        }

        entry<ItemDetail>(
            metadata = ListDetailSceneStrategy.detailPane,
        ) { key ->
            ItemDetailPane(
                itemId = key.id,
                onBack = { backStack.removeLastOrNull() },
            )
        }
    },
)
```

On wide screens both panes display side by side; on narrow screens they show
one at a time with standard back navigation.

---

## Returning Results

Pass a callback lambda or use a shared state holder to return results from a
navigation flow.

```kotlin
@Serializable
data class PickColor(val requestId: String) : NavKey

@Composable
fun AppNavigation() {
    val backStack = rememberNavBackStack(startKey = Home)

    // Shared result holder
    var pickedColor by remember { mutableStateOf<Color?>(null) }

    NavDisplay(
        backStack = backStack,
        entryDecorators = listOf(SavedStateNavEntryDecorator),
        entryProvider = entryProvider {
            entry<Home> {
                HomeScreen(
                    selectedColor = pickedColor,
                    onPickColor = { backStack.add(PickColor("home")) },
                )
            }

            entry<PickColor> {
                ColorPickerScreen(
                    onColorSelected = { color ->
                        pickedColor = color
                        backStack.removeLastOrNull()
                    },
                    onCancel = { backStack.removeLastOrNull() },
                )
            }
        },
    )
}
```

---

## Hilt / ViewModel Integration

Use `ViewModelStoreNavEntryDecorator` to scope ViewModels to each back-stack
entry. Combine with `hiltViewModel()` for injection.

```kotlin
// build.gradle.kts
dependencies {
    implementation("androidx.navigation3:navigation3-hilt:1.0.0")
    implementation("androidx.hilt:hilt-navigation-compose:1.2.0")
}
```

```kotlin
@HiltViewModel
class ProfileViewModel @Inject constructor(
    private val repository: ProfileRepository,
) : ViewModel() {
    // ...
}

// In NavDisplay entryProvider
entry<Profile> { key ->
    val viewModel: ProfileViewModel = hiltViewModel()
    ProfileScreen(viewModel = viewModel, onBack = { backStack.removeLastOrNull() })
}
```

The ViewModel is created when the entry appears on the back stack and cleared
when the entry is removed, matching the expected lifecycle.

---

## View Interop

Mix Navigation 3 with existing Fragment-based screens using
`AndroidViewBinding` or `ComposeView` bridges.

```kotlin
// Hosting a Fragment inside a Nav3 entry
entry<LegacySettings> {
    AndroidViewBinding(LegacySettingsFragmentBinding::inflate)
}

// Hosting a Nav3 composable inside a Fragment
class HostFragment : Fragment() {
    override fun onCreateView(
        inflater: LayoutInflater,
        container: ViewGroup?,
        savedInstanceState: Bundle?,
    ): View = ComposeView(requireContext()).apply {
        setContent {
            AppNavigation()
        }
    }
}
```

Prefer migrating Fragments to composable entries incrementally rather than
maintaining long-term interop bridges.

---

## Preview: 1.2.0-alpha02

> Still alpha; the API may change.

1.2 builds on 1.1 with several result and back-handling improvements:

- **`ResultEventBus`** API: replaces the previous pattern of manually passing results between entries by providing a centralized, type-safe event dispatch channel.

```kotlin
// Pseudocode preview — alpha API subject to change
val bus = rememberResultEventBus()

entry<PickColor> {
    ColorPickerScreen(
        onColorSelected = { color ->
            bus.post(ColorPicked(color))
            backStack.removeLastOrNull()
        },
    )
}

entry<Home> {
    LaunchedEffect(Unit) {
        bus.events<ColorPicked>().collect { event ->
            // handle picked color
        }
    }
}
```

- **`NavigationBackHandler`** refactor: the original single `onBack` callback has been split into `onBackCompleted` (fired when the gesture completes) plus a new `onBackCancelled` (fired when the gesture is cancelled), making it easier to implement fine-grained animation and state rollback for predictive back gestures.

```kotlin
NavigationBackHandler(
    onBackCompleted = { backStack.removeLastOrNull() },
    onBackCancelled = { /* roll back any in-progress preview animation */ },
)
```
