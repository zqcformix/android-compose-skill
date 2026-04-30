---
source_url: https://developer.android.com/develop/ui/compose/accessibility
volatility: low
last_reviewed: 2026-04-30
compose_bom_verified: "2026.04.01"
---
# Jetpack Compose Accessibility

Reference: https://developer.android.com/develop/ui/compose/accessibility

## 1. Semantics API

The semantics system provides meaning to UI elements for accessibility services like TalkBack.

```kotlin
// Basic semantics modifier
Text(
    text = "Welcome",
    modifier = Modifier.semantics {
        contentDescription = "Welcome message"
        stateDescription = "Active"
        role = Role.Button
        heading()
    }
)

// contentDescription for images
Image(
    painter = painterResource(R.drawable.profile),
    contentDescription = "User profile photo",
    modifier = Modifier.size(48.dp)
)

// contentDescription for icons
Icon(
    imageVector = Icons.Default.Settings,
    contentDescription = "Open settings"
)
```

Key semantics properties:
- `contentDescription` -- text read aloud by screen readers
- `stateDescription` -- describes the current state (e.g., "On", "50 percent")
- `role` -- declares the element type (Button, Checkbox, Switch, Tab, Image, etc.)
- `heading()` -- marks element as a section heading
- `InputText` -- captures the original text **before** any `OutputTransformation`
  is applied. This makes the underlying value available to TalkBack, tests,
  and Autofill even when the rendered text differs from the source (e.g.,
  password masking, phone-number formatting). Reference:
  https://developer.android.com/develop/ui/compose/accessibility/semantics

## 2. Merging Semantics

Use `mergeDescendants = true` to combine child semantics into a single accessible node. This is essential for clickable containers with multiple text elements.

```kotlin
// Without merging: TalkBack reads "John Doe", then "Software Engineer" separately
// With merging: TalkBack reads "John Doe, Software Engineer" as one item

@Composable
fun ContactCard(name: String, title: String, onClick: () -> Unit) {
    Row(
        modifier = Modifier
            .fillMaxWidth()
            .clickable(onClick = onClick)  // clickable auto-merges descendants
            .padding(16.dp)
    ) {
        Column {
            Text(text = name, style = MaterialTheme.typography.titleMedium)
            Text(text = title, style = MaterialTheme.typography.bodyMedium)
        }
    }
}

// Explicit merging for non-clickable containers
Row(
    modifier = Modifier.semantics(mergeDescendants = true) {}
) {
    Icon(Icons.Default.Star, contentDescription = null)
    Text("Favorite item")
}
```

When to merge:
- Clickable cards/rows with multiple text elements (clickable does this automatically)
- Groups that should be read as a single unit
- Icon + label combinations

## 3. Clearing Semantics

Use `clearAndSetSemantics` to replace all descendant semantics with a custom description. Useful when the default semantics are misleading or redundant.

```kotlin
// Custom toggle that replaces default checkbox semantics
@Composable
fun CustomToggle(
    label: String,
    checked: Boolean,
    onCheckedChange: (Boolean) -> Unit
) {
    Row(
        modifier = Modifier
            .toggleable(
                value = checked,
                role = Role.Switch,
                onValueChange = onCheckedChange
            )
            .clearAndSetSemantics {
                contentDescription = label
                stateDescription = if (checked) "Enabled" else "Disabled"
            }
            .padding(16.dp),
        verticalAlignment = Alignment.CenterVertically
    ) {
        Text(text = label, modifier = Modifier.weight(1f))
        Switch(checked = checked, onCheckedChange = null)
    }
}
```

When to use:
- Custom toggle/switch components where default semantics duplicate information
- Decorative sub-elements that should not be read individually
- Replacing confusing auto-generated descriptions

## 4. Touch Target Size

All interactive elements must have a minimum touch target of 48dp x 48dp per Material Design guidelines.

```kotlin
// Explicit minimum size
IconButton(
    onClick = { /* ... */ },
    modifier = Modifier.sizeIn(minWidth = 48.dp, minHeight = 48.dp)
) {
    Icon(Icons.Default.Close, contentDescription = "Close")
}

// Small icon with adequate touch target
Icon(
    imageVector = Icons.Default.Info,
    contentDescription = "More info",
    modifier = Modifier
        .size(24.dp)
        .clickable { /* ... */ }
        .sizeIn(minWidth = 48.dp, minHeight = 48.dp)
)
```

Material 3 components (`Button`, `IconButton`, `Checkbox`, `Switch`, etc.) handle minimum touch target sizing automatically. Only manual sizing is needed for custom interactive elements.

## 5. Traversal Order

By default, accessibility services traverse nodes top-to-bottom, left-to-right. Override this with `traversalIndex` and `isTraversalGroup`.

```kotlin
@Composable
fun CustomTraversalScreen() {
    Box(
        modifier = Modifier
            .fillMaxSize()
            .semantics { isTraversalGroup = true }
    ) {
        // Floating action button read FIRST despite being at the bottom
        FloatingActionButton(
            onClick = { /* ... */ },
            modifier = Modifier
                .align(Alignment.BottomEnd)
                .semantics { traversalIndex = -1f }
        ) {
            Icon(Icons.Default.Add, contentDescription = "Add new item")
        }

        // Main content read after FAB
        Column(
            modifier = Modifier.semantics { traversalIndex = 0f }
        ) {
            Text("Item 1")
            Text("Item 2")
            Text("Item 3")
        }
    }
}

// Group related elements for traversal
Row(
    modifier = Modifier.semantics { isTraversalGroup = true }
) {
    Text("Username:")
    TextField(value = name, onValueChange = { name = it })
}
```

- Lower `traversalIndex` values are traversed first
- `isTraversalGroup = true` ensures children are read together before moving on

## 6. Content Descriptions

Provide meaningful descriptions for non-text content. Omit descriptions for purely decorative elements.

```kotlin
// GOOD: Meaningful description
Icon(
    imageVector = Icons.Default.ShoppingCart,
    contentDescription = "Shopping cart, 3 items"
)

// GOOD: Decorative icon, no description needed
Icon(
    imageVector = Icons.Default.ChevronRight,
    contentDescription = null  // decorative, parent is clickable
)

// BAD: Redundant with visible text
Row {
    Icon(
        imageVector = Icons.Default.Email,
        contentDescription = "Email icon"  // BAD: says "icon"
    )
    Text("Email")
}

// GOOD: Icon paired with text, mark icon as decorative
Row(modifier = Modifier.semantics(mergeDescendants = true) {}) {
    Icon(
        imageVector = Icons.Default.Email,
        contentDescription = null  // text already provides context
    )
    Text("Email")
}

// GOOD: Descriptive for standalone images
Image(
    painter = painterResource(R.drawable.chart),
    contentDescription = "Sales chart showing 20% growth in Q4"
)

// BAD: Vague description
Image(
    painter = painterResource(R.drawable.chart),
    contentDescription = "Image"  // BAD: not helpful
)
```

## 7. Headings

Mark section titles as headings so screen reader users can jump between sections quickly.

```kotlin
@Composable
fun SettingsScreen() {
    LazyColumn {
        item {
            Text(
                text = "Account",
                style = MaterialTheme.typography.titleLarge,
                modifier = Modifier.semantics { heading() }
            )
        }
        item { SettingItem("Username", "john_doe") }
        item { SettingItem("Email", "john@example.com") }

        item {
            Text(
                text = "Notifications",
                style = MaterialTheme.typography.titleLarge,
                modifier = Modifier.semantics { heading() }
            )
        }
        item { SettingToggle("Push notifications", enabled = true) }
        item { SettingToggle("Email alerts", enabled = false) }
    }
}
```

TalkBack users can swipe up/down with the headings navigation setting to jump between sections.

## 8. Custom Actions

Add custom actions to provide accessible alternatives for gestures like swipe-to-dismiss or long-press.

```kotlin
@Composable
fun EmailItem(
    email: Email,
    onArchive: () -> Unit,
    onDelete: () -> Unit
) {
    Row(
        modifier = Modifier
            .fillMaxWidth()
            .clickable { /* open email */ }
            .semantics {
                customActions = listOf(
                    CustomAccessibilityAction("Archive") {
                        onArchive()
                        true
                    },
                    CustomAccessibilityAction("Delete") {
                        onDelete()
                        true
                    }
                )
            }
            .padding(16.dp)
    ) {
        Column {
            Text(text = email.subject, style = MaterialTheme.typography.titleMedium)
            Text(text = email.preview, style = MaterialTheme.typography.bodyMedium)
        }
    }
}
```

Custom actions appear in TalkBack's action menu (swipe up then down), providing alternatives for gestures that screen reader users cannot perform.

## 9. Live Regions

Announce dynamic content changes automatically to screen reader users.

```kotlin
@Composable
fun ItemCounter(count: Int) {
    Text(
        text = "Items in cart: $count",
        modifier = Modifier.semantics {
            liveRegion = LiveRegionMode.Polite  // waits for current speech to finish
        }
    )
}

// Assertive: interrupts current speech (use sparingly for critical updates)
@Composable
fun ErrorBanner(message: String) {
    if (message.isNotEmpty()) {
        Text(
            text = message,
            color = MaterialTheme.colorScheme.error,
            modifier = Modifier.semantics {
                liveRegion = LiveRegionMode.Assertive
            }
        )
    }
}
```

- `Polite` -- waits for current speech to finish before announcing (counters, status updates)
- `Assertive` -- interrupts immediately (error messages, critical alerts)

## 10. Testing Accessibility

Use Compose testing APIs to verify accessibility properties.

```kotlin
@get:Rule
val composeTestRule = createComposeRule()

@Test
fun profileImage_hasContentDescription() {
    composeTestRule.setContent {
        ProfileImage(user = testUser)
    }

    composeTestRule
        .onNodeWithContentDescription("Profile photo for Jane Doe")
        .assertIsDisplayed()
}

@Test
fun settingsSection_hasHeading() {
    composeTestRule.setContent {
        SettingsScreen()
    }

    composeTestRule
        .onNodeWithText("Account")
        .assertIsDisplayed()
        .assert(SemanticsMatcher.keyIsDefined(SemanticsProperties.Heading))
}

@Test
fun toggleSwitch_hasCorrectState() {
    composeTestRule.setContent {
        CustomToggle(label = "Dark mode", checked = true, onCheckedChange = {})
    }

    composeTestRule
        .onNodeWithContentDescription("Dark mode")
        .assertIsToggleable()
        .assertIsOn()
}
```

Additional testing tools:
- **Compose UI Check** (Android Studio) -- lint inspections for accessibility issues
- **Accessibility Scanner** app -- runtime checks on device
- **Espresso accessibility checks** -- `AccessibilityChecks.enable()` in instrumented tests
- **Compose 1.8+ Accessibility Test Framework integration** -- starting from
  Compose 1.8, the Accessibility Test Framework (ATF) is integrated directly
  into Compose tests. Call `enableAccessibilityChecks()` on a `ComposeTestRule`
  (or via the equivalent Espresso entry point) and the framework will
  automatically flag issues such as missing content descriptions, low contrast,
  and undersized touch targets during normal UI assertions. References:
  https://developer.android.com/develop/ui/compose/accessibility/testing
  https://android-developers.googleblog.com/2025/05/whats-new-in-jetpack-compose.html
