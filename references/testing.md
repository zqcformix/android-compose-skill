---
source_url: https://developer.android.com/develop/ui/compose/testing
volatility: low
last_reviewed: 2026-04-30
compose_bom_verified: "2026.04.01"
---
# Compose Testing

Reference: https://developer.android.com/develop/ui/compose/testing

> **Important migration note (BOM 2026.04.01):** Compose Test now defaults to the **v2 testing API**, backed by **`StandardTestDispatcher`**. Coroutines are **no longer auto-advanced** — you must manually advance the virtual clock. The **v1 testing API is deprecated**; migrate as soon as possible. Legacy tests that rely on the "execute immediately" semantics of `UnconfinedTestDispatcher` may hang or assert prematurely under the new default. See section 11 and the April What's New post: https://android-developers.googleblog.com/2026/04/jetpack-compose-april-2026-updates.html

## 1. Setup

### Dependencies

```kotlin
// build.gradle.kts
androidTestImplementation("androidx.compose.ui:ui-test-junit4:$composeVersion")
debugImplementation("androidx.compose.ui:ui-test-manifest:$composeVersion")
```

The `ui-test-manifest` dependency is required in the `debug` configuration so
the test infrastructure can launch the Compose activity.

### Test Rules

- `createComposeRule()` -- lightweight rule that creates a blank Compose host.
  Best for testing isolated composables without an Activity dependency.
- `createAndroidComposeRule<Activity>()` -- launches a real Activity. Required
  when you need Activity context, Hilt injection, or system-level features.

```kotlin
@RunWith(AndroidJUnit4::class)
class GreetingTest {

    @get:Rule
    val composeTestRule = createComposeRule()

    @Test
    fun greeting_isDisplayed() {
        composeTestRule.setContent {
            MyAppTheme {
                Greeting(name = "World")
            }
        }

        composeTestRule.onNodeWithText("Hello, World!").assertIsDisplayed()
    }
}
```

---

## 2. Finders

Finders locate semantic nodes in the Compose tree.

### Single-node finders

```kotlin
// Find by visible text
composeTestRule.onNodeWithText("Submit")

// Find by accessibility content description
composeTestRule.onNodeWithContentDescription("Close dialog")

// Find by testTag (see section 5)
composeTestRule.onNodeWithTag("login_button")
```

### Multi-node finders

```kotlin
// Returns all nodes matching the text
composeTestRule.onAllNodesWithText("Item")
    .assertCountEquals(3)

composeTestRule.onAllNodesWithTag("list_item")
    .onFirst()
    .assertIsDisplayed()
```

### Matchers for complex queries

Use `SemanticsMatcher` helpers when simple finders are not enough.

```kotlin
import androidx.compose.ui.test.hasText
import androidx.compose.ui.test.hasClickAction

// Combine matchers with `and` / `or`
composeTestRule.onNode(
    hasText("Delete") and hasClickAction()
).performClick()

// Filter among multiple matches
composeTestRule.onAllNodes(hasText("Option"))
    .filter(hasClickAction())
    .assertCountEquals(2)
```

---

## 3. Actions

Actions simulate user interactions on found nodes.

```kotlin
// Click
composeTestRule.onNodeWithText("Login").performClick()

// Text input -- the node must be a TextField
composeTestRule.onNodeWithTag("email_field").performTextInput("user@example.com")

// Clear and replace text
composeTestRule.onNodeWithTag("email_field").performTextClearance()
composeTestRule.onNodeWithTag("email_field").performTextReplacement("new@example.com")

// Scroll a node into view (works inside LazyColumn / Column with verticalScroll)
composeTestRule.onNodeWithText("Item 50").performScrollTo()

// Touch gestures
composeTestRule.onNodeWithTag("pager").performTouchInput {
    swipeLeft()
}

composeTestRule.onNodeWithTag("list").performTouchInput {
    swipeUp()
}
```

---

## 4. Assertions

Assertions verify node state after interactions.

```kotlin
// Visibility
composeTestRule.onNodeWithText("Welcome").assertIsDisplayed()
composeTestRule.onNodeWithText("Error").assertIsNotDisplayed()

// Enabled / disabled
composeTestRule.onNodeWithTag("submit_btn").assertIsEnabled()
composeTestRule.onNodeWithTag("submit_btn").assertIsNotEnabled()

// Text content (exact match against all text values on the node)
composeTestRule.onNodeWithTag("title").assertTextEquals("Dashboard")

// Text contains (substring match)
composeTestRule.onNodeWithTag("message").assertTextContains("success")

// Node does not exist in the tree at all
composeTestRule.onNodeWithText("Loading...").assertDoesNotExist()

// Exists but may or may not be visible
composeTestRule.onNodeWithTag("hidden_field").assertExists()
```

---

## 5. Semantics and TestTags

### Modifier.testTag

Assign a stable tag to any composable for test-only identification.

```kotlin
@Composable
fun LoginButton(onClick: () -> Unit) {
    Button(
        onClick = onClick,
        modifier = Modifier.testTag("login_button")
    ) {
        Text("Log in")
    }
}

// In test:
composeTestRule.onNodeWithTag("login_button").performClick()
```

### Modifier.semantics

Provide accessibility metadata that both tests and screen readers consume.

```kotlin
Image(
    painter = painterResource(R.drawable.logo),
    contentDescription = null, // decorative
    modifier = Modifier.semantics {
        contentDescription = "Company logo"
    }
)
```

### When to use testTag vs semantics

| Scenario | Approach |
|---|---|
| Element already has meaningful accessible text | Use `onNodeWithText` or `onNodeWithContentDescription` |
| Element is purely structural / no user-facing label | Use `Modifier.testTag` |
| Multiple identical labels on screen | Use `Modifier.testTag` to disambiguate |
| Accessibility matters for the element | Prefer semantic properties over testTag |

Prefer semantic-based finders when possible -- they verify that your UI is
accessible. Fall back to `testTag` when no stable semantic property exists.

```kotlin
// Good: relies on real semantic info
composeTestRule.onNodeWithContentDescription("Delete item").performClick()

// Acceptable: no natural label for this container
composeTestRule.onNodeWithTag("header_section").assertIsDisplayed()
```

---

## 6. Synchronization

### Auto-waiting

Compose tests automatically synchronize with the UI. The framework waits for
all pending recompositions, animations, and coroutine-based work tracked by
the Compose clock before executing the next action or assertion.

### Manual synchronization

```kotlin
// Wait until the composition is fully idle
composeTestRule.waitForIdle()

// Wait until a condition is met (default timeout: 1 second)
composeTestRule.waitUntil(timeoutMillis = 5_000) {
    composeTestRule
        .onAllNodesWithTag("loaded_item")
        .fetchSemanticsNodes()
        .isNotEmpty()
}
```

### Handling async operations

For operations outside Compose's awareness (network calls, database queries),
use `waitUntil` to poll for expected UI state.

```kotlin
@Test
fun search_showsResults() {
    composeTestRule.setContent {
        SearchScreen()
    }

    composeTestRule.onNodeWithTag("search_field")
        .performTextInput("Compose")

    composeTestRule.onNodeWithTag("search_button")
        .performClick()

    // Network call happens -- Compose does not know about it
    composeTestRule.waitUntil(timeoutMillis = 10_000) {
        composeTestRule
            .onAllNodesWithTag("result_item")
            .fetchSemanticsNodes()
            .isNotEmpty()
    }

    composeTestRule.onAllNodesWithTag("result_item")
        .assertCountEquals(5)
}
```

---

## 7. Testing State and Interactions

Follow the pattern: **set content -> find node -> perform action -> assert result**.

```kotlin
@Composable
fun CounterScreen() {
    var count by remember { mutableIntStateOf(0) }
    Column(horizontalAlignment = Alignment.CenterHorizontally) {
        Text(
            text = "Count: $count",
            modifier = Modifier.testTag("count_label")
        )
        Button(
            onClick = { count++ },
            modifier = Modifier.testTag("increment_button")
        ) {
            Text("Increment")
        }
    }
}

@Test
fun counter_incrementsOnClick() {
    composeTestRule.setContent {
        CounterScreen()
    }

    // Initial state
    composeTestRule.onNodeWithTag("count_label")
        .assertTextEquals("Count: 0")

    // Perform action
    composeTestRule.onNodeWithTag("increment_button")
        .performClick()

    // Assert result
    composeTestRule.onNodeWithTag("count_label")
        .assertTextEquals("Count: 1")

    // Multiple clicks
    repeat(4) {
        composeTestRule.onNodeWithTag("increment_button").performClick()
    }
    composeTestRule.onNodeWithTag("count_label")
        .assertTextEquals("Count: 5")
}
```

---

## 8. Testing with ViewModel

### Using createAndroidComposeRule with Hilt

```kotlin
@HiltAndroidTest
@RunWith(AndroidJUnit4::class)
class ProfileScreenTest {

    @get:Rule(order = 0)
    val hiltRule = HiltAndroidRule(this)

    @get:Rule(order = 1)
    val composeTestRule = createAndroidComposeRule<MainActivity>()

    @Test
    fun profileScreen_displaysUserName() {
        composeTestRule.onNodeWithTag("user_name")
            .assertTextEquals("Jane Doe")
    }
}
```

### Fake / mock ViewModel pattern

Decouple the composable from the real ViewModel to test UI logic in isolation.

```kotlin
// Production screen accepts ViewModel state and callbacks
@Composable
fun ProfileScreen(
    uiState: ProfileUiState,
    onEditClick: () -> Unit,
) {
    Column {
        Text(
            text = uiState.name,
            modifier = Modifier.testTag("user_name")
        )
        Button(
            onClick = onEditClick,
            modifier = Modifier.testTag("edit_button")
        ) {
            Text("Edit")
        }
    }
}

// Test drives the composable with fake state
@Test
fun profileScreen_showsNameFromState() {
    val fakeState = ProfileUiState(name = "Test User", email = "test@mail.com")

    composeTestRule.setContent {
        ProfileScreen(
            uiState = fakeState,
            onEditClick = {}
        )
    }

    composeTestRule.onNodeWithTag("user_name")
        .assertTextEquals("Test User")
}

@Test
fun profileScreen_editButtonCallsCallback() {
    var editClicked = false

    composeTestRule.setContent {
        ProfileScreen(
            uiState = ProfileUiState(name = "User", email = ""),
            onEditClick = { editClicked = true }
        )
    }

    composeTestRule.onNodeWithTag("edit_button").performClick()
    assertTrue(editClicked)
}
```

---

## 9. Common Patterns

### Testing navigation transitions

```kotlin
@Test
fun tappingItem_navigatesToDetail() {
    composeTestRule.setContent {
        val navController = rememberNavController()
        AppNavGraph(navController = navController)
    }

    composeTestRule.onNodeWithText("Item A").performClick()
    composeTestRule.onNodeWithText("Detail for Item A").assertIsDisplayed()
}
```

### Testing lazy lists

```kotlin
@Test
fun lazyColumn_scrollsToItem() {
    composeTestRule.setContent {
        LazyColumn(modifier = Modifier.testTag("my_list")) {
            items(100) { index ->
                Text(
                    text = "Item $index",
                    modifier = Modifier.testTag("item_$index")
                )
            }
        }
    }

    // scrollToNode scrolls the lazy list until the matcher is satisfied
    composeTestRule.onNodeWithTag("my_list")
        .performScrollToNode(hasTestTag("item_75"))

    composeTestRule.onNodeWithTag("item_75").assertIsDisplayed()
}
```

### Testing dialogs and bottom sheets

```kotlin
@Test
fun deleteButton_showsConfirmationDialog() {
    composeTestRule.setContent {
        ItemScreen()
    }

    composeTestRule.onNodeWithTag("delete_button").performClick()

    // Dialog content lives in a separate window -- finders still work
    composeTestRule.onNodeWithText("Are you sure?").assertIsDisplayed()
    composeTestRule.onNodeWithText("Cancel").performClick()
    composeTestRule.onNodeWithText("Are you sure?").assertDoesNotExist()
}
```

---

## 10. Accessibility Auto-Checks (Compose 1.8+)

Starting with Compose **1.8**, the Accessibility Test Framework (ATF) is
integrated into the Compose test runtime. Enabling it makes every assertion
on a `ComposeTestRule` also run automated accessibility checks (missing
content descriptions, insufficient contrast, undersized touch targets, etc.)
without writing per-property assertions.

```kotlin
@RunWith(AndroidJUnit4::class)
class AccessibilityAutoCheckTest {

    @get:Rule
    val composeTestRule = createComposeRule()

    @Before
    fun enableA11yChecks() {
        // Compose 1.8+: turn on automatic accessibility validation
        // for every interaction performed via this rule.
        composeTestRule.enableAccessibilityChecks()
    }

    @Test
    fun loginScreen_passesAccessibilityChecks() {
        composeTestRule.setContent {
            AppTheme { LoginScreen() }
        }

        // ATF runs automatically on each assertion / action.
        composeTestRule.onNodeWithText("Sign in").performClick()
    }
}
```

If the exact API name on your BOM differs, consult the official guide:
https://developer.android.com/develop/ui/compose/accessibility/testing

The same ATF integration is available from Espresso when interacting with
Compose hierarchies, so mixed Compose + View test suites get the same
coverage.

---

## 11. Default Now: StandardTestDispatcher (v2 testing API)

**As of BOM 2026.04.01, the Compose testing framework defaults to the v2 testing API**,
backed by `StandardTestDispatcher`, which provides coroutine behavior closer to
production: coroutines are **not** executed immediately and the virtual clock
must be advanced explicitly. The **v1 testing API is deprecated** — migrate as
soon as possible.

Key impacts:

- Legacy tests that rely on the "execute immediately" semantics of
  `UnconfinedTestDispatcher` may, under the new default:
  - assert against an initial UI that has not yet been driven by coroutines
    immediately after `setContent { }`;
  - hit `waitUntil` timeouts or hang because the clock is never advanced.
- After an action, you must manually advance the main clock so that state
  changes driven by `LaunchedEffect` / `produceState` / `snapshotFlow` and
  similar APIs propagate to the next frame.

```kotlin
@Test
fun search_showsResults_v2() {
    composeTestRule.setContent { SearchScreen() }

    composeTestRule.onNodeWithTag("search_field")
        .performTextInput("Compose")
    composeTestRule.onNodeWithTag("search_button")
        .performClick()

    // v2: coroutines are no longer auto-advanced — manually advance the virtual clock
    // so the viewModel's LaunchedEffect / flow can complete
    composeTestRule.mainClock.advanceTimeBy(1_000) // pseudocode: refer to the official API for the exact name

    // Then assert the result (still combine with waitUntil for external IO if needed)
    composeTestRule.onAllNodesWithTag("result_item")
        .assertCountEquals(5)
}
```

If you need to retain the old "auto-advance" behavior for incremental migration,
you can temporarily disable `mainClock.autoAdvance` (toggle it the other way) in
your tests, or use the compatibility options of `runComposeUiTest { }`. Refer
to the official migration guide for BOM 2026.04.01 for the exact API names:

- April What's New: https://android-developers.googleblog.com/2026/04/jetpack-compose-april-2026-updates.html
- Official testing documentation: https://developer.android.com/develop/ui/compose/testing
