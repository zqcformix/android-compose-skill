---
source_url: https://developer.android.com/develop/ui/compose/api-guidelines
volatility: low
last_reviewed: 2026-04-30
compose_bom_verified: "2026.04.01"
---
# Jetpack Compose API Guidelines

Reference: https://developer.android.com/develop/ui/compose/api-guidelines

---

## 1. Naming Conventions

### Unit-returning @Composable functions: PascalCase nouns

Functions that emit UI into the composition tree return `Unit` and MUST be named
as PascalCase nouns describing **what** they represent, not **how** they render.

```kotlin
// GOOD - PascalCase noun
@Composable
fun ProfileCard(user: User) { /* ... */ }

// GOOD
@Composable
fun FancyButton(onClick: () -> Unit, content: @Composable () -> Unit) { /* ... */ }

// BAD - camelCase
@Composable
fun profileCard(user: User) { /* ... */ }

// BAD - verb/imperative (describes action, not thing)
@Composable
fun RenderProfile(user: User) { /* ... */ }

// BAD - verb prefix
@Composable
fun DrawFancyButton(onClick: () -> Unit) { /* ... */ }
```

### Value-returning @Composable functions: standard Kotlin conventions

Composables that return a value follow normal Kotlin naming rules (camelCase).

```kotlin
// GOOD - returns a Color, standard Kotlin naming
@Composable
fun contentColor(): Color { /* ... */ }
```

### Functions that remember: `remember` prefix

Any composable that internally calls `remember` to cache an object MUST use the
`remember` prefix so callers know the result is tied to the composition.

```kotlin
// GOOD
@Composable
fun rememberScrollState(initial: Int = 0): ScrollState {
    return remember { ScrollState(initial) }
}

// GOOD
@Composable
fun rememberCoroutineScope(): CoroutineScope { /* ... */ }

// BAD - hides the fact that state is remembered
@Composable
fun createScrollState(initial: Int = 0): ScrollState {
    return remember { ScrollState(initial) }
}
```

### CompositionLocals: `Local` prefix

All `CompositionLocal` declarations MUST be prefixed with `Local`.

```kotlin
// GOOD
val LocalTheme = compositionLocalOf<Theme> { DefaultTheme }
val LocalContentColor = compositionLocalOf { Color.Black }

// BAD - missing Local prefix
val CurrentTheme = compositionLocalOf<Theme> { DefaultTheme }
val AppColors = staticCompositionLocalOf { DefaultColors }
```

---

## 2. Emit vs Return Rule

A single `@Composable` function MUST NOT both emit UI nodes and return a value.
This keeps the mental model clear: a composable either **is something** (emits)
or **provides something** (returns).

```kotlin
// BAD - emits UI AND returns a value
@Composable
fun StatusBar(title: String): Size {
    Row(modifier = Modifier.fillMaxWidth()) {
        Text(title)
    }
    return Size(100, 48) // violation: emitting + returning
}

// GOOD - only emits
@Composable
fun StatusBar(title: String) {
    Row(modifier = Modifier.fillMaxWidth()) {
        Text(title)
    }
}

// GOOD - only returns a value (no UI emission)
@Composable
fun rememberStatusBarState(): StatusBarState {
    return remember { StatusBarState() }
}

// If you need layout information, use callbacks or modifiers:
@Composable
fun StatusBar(
    title: String,
    onSized: (IntSize) -> Unit = {},
) {
    Row(
        modifier = Modifier
            .fillMaxWidth()
            .onSizeChanged(onSized)
    ) {
        Text(title)
    }
}
```

---

## 3. Parameter Ordering

Parameters MUST follow this order:

1. Required parameters
2. `modifier: Modifier = Modifier`
3. Optional parameters (with defaults)
4. Trailing `@Composable` lambda (`content`)

```kotlin
// GOOD - correct order
@Composable
fun AlertDialog(
    // 1. Required
    onDismissRequest: () -> Unit,
    confirmButton: @Composable () -> Unit,
    // 2. Modifier
    modifier: Modifier = Modifier,
    // 3. Optional with defaults
    dismissButton: @Composable (() -> Unit)? = null,
    title: @Composable (() -> Unit)? = null,
    shape: Shape = AlertDialogDefaults.shape,
    containerColor: Color = AlertDialogDefaults.containerColor,
    // 4. Trailing content lambda
    content: @Composable () -> Unit,
)

// GOOD - simple component
@Composable
fun UserAvatar(
    imageUrl: String,                         // required
    modifier: Modifier = Modifier,            // modifier
    size: Dp = 40.dp,                         // optional
    placeholder: @Composable () -> Unit = {}, // trailing lambda
)

// BAD - modifier not in correct position
@Composable
fun UserAvatar(
    modifier: Modifier = Modifier,  // wrong: before required params
    imageUrl: String,
    size: Dp = 40.dp,
)
```

---

## 4. Modifier Conventions

### MUST accept `modifier: Modifier = Modifier` as first optional parameter

Every composable that emits UI MUST accept a modifier parameter.

```kotlin
// GOOD
@Composable
fun LoadingIndicator(
    isLoading: Boolean,
    modifier: Modifier = Modifier,
) {
    if (isLoading) {
        CircularProgressIndicator(modifier = modifier)
    }
}

// BAD - no modifier parameter
@Composable
fun LoadingIndicator(isLoading: Boolean) {
    if (isLoading) {
        CircularProgressIndicator()
    }
}
```

### MUST apply modifier to the root-most layout node

```kotlin
// GOOD - modifier on root layout
@Composable
fun SearchBar(
    query: String,
    onQueryChange: (String) -> Unit,
    modifier: Modifier = Modifier,
) {
    Row(modifier = modifier.fillMaxWidth()) { // applied to root
        Icon(Icons.Default.Search, contentDescription = null)
        TextField(value = query, onValueChange = onQueryChange)
    }
}

// BAD - modifier on inner element
@Composable
fun SearchBar(
    query: String,
    onQueryChange: (String) -> Unit,
    modifier: Modifier = Modifier,
) {
    Row(modifier = Modifier.fillMaxWidth()) { // ignored incoming modifier
        TextField(
            value = query,
            onValueChange = onQueryChange,
            modifier = modifier, // wrong node
        )
    }
}
```

### MAY concatenate to the end, MUST NOT prepend

```kotlin
// GOOD - internal modifiers appended after caller's modifier
@Composable
fun RoundedCard(
    modifier: Modifier = Modifier,
    content: @Composable () -> Unit,
) {
    Surface(
        modifier = modifier
            .clip(RoundedCornerShape(16.dp))  // appended
            .shadow(4.dp),                     // appended
    ) {
        content()
    }
}

// BAD - internal modifiers prepended before caller's modifier
@Composable
fun RoundedCard(
    modifier: Modifier = Modifier,
    content: @Composable () -> Unit,
) {
    Surface(
        modifier = Modifier
            .clip(RoundedCornerShape(16.dp))
            .shadow(4.dp)
            .then(modifier),  // caller's modifier applied last - wrong
    ) {
        content()
    }
}
```

### MUST NOT have multiple modifier parameters

```kotlin
// BAD - multiple modifier params
@Composable
fun FancyDialog(
    modifier: Modifier = Modifier,
    contentModifier: Modifier = Modifier,  // violation
    buttonModifier: Modifier = Modifier,   // violation
    content: @Composable () -> Unit,
) { /* ... */ }

// GOOD - use slot APIs instead of extra modifier params
@Composable
fun FancyDialog(
    modifier: Modifier = Modifier,
    buttons: @Composable () -> Unit = {},
    content: @Composable () -> Unit,
) { /* ... */ }
```

---

## 5. Slot API Pattern

Replace rigid typed parameters with `@Composable () -> Unit` lambdas to give
callers full control over what and how content is rendered.

> **Icon usage convention:** The `Icons.Default.*` references in the examples below come from the `androidx.compose.material.icons` library and are shown only to illustrate slot/modifier shapes. For new code, prefer Google Fonts' **Material Symbols** (https://fonts.google.com/icons); the `androidx.compose.material.icons` library is no longer recommended.

### Bad: rigid typed parameters

```kotlin
// BAD - inflexible, hard to extend
@Composable
fun TopAppBar(
    title: String,
    navigationIconResId: Int? = null,
    onNavigationClick: (() -> Unit)? = null,
    actionIcons: List<Int> = emptyList(),
    modifier: Modifier = Modifier,
) { /* ... */ }

// Caller is locked into String titles and resource IDs
TopAppBar(
    title = "Home",
    navigationIconResId = R.drawable.ic_menu,
    onNavigationClick = { openDrawer() },
)
```

### Good: slot APIs

```kotlin
// GOOD - fully flexible via slots
@Composable
fun TopAppBar(
    title: @Composable () -> Unit,
    modifier: Modifier = Modifier,
    navigationIcon: @Composable () -> Unit = {},
    actions: @Composable RowScope.() -> Unit = {},
) { /* ... */ }

// Caller has complete freedom
TopAppBar(
    title = {
        Row(verticalAlignment = Alignment.CenterVertically) {
            Icon(Icons.Default.Star, contentDescription = null)
            Spacer(Modifier.width(8.dp))
            Text("Favorites")
        }
    },
    navigationIcon = {
        IconButton(onClick = { openDrawer() }) {
            Icon(Icons.Default.Menu, contentDescription = "Menu")
        }
    },
)
```

### Primary slot named `content`, placed last

```kotlin
@Composable
fun Card(
    modifier: Modifier = Modifier,
    shape: Shape = CardDefaults.shape,
    elevation: Dp = CardDefaults.elevation,
    content: @Composable ColumnScope.() -> Unit, // last, named content
) {
    Surface(modifier = modifier, shape = shape, shadowElevation = elevation) {
        Column(content = content)
    }
}

// Caller uses trailing lambda syntax
Card(elevation = 8.dp) {
    Text("Title")
    Text("Subtitle")
}
```

### Scope interfaces

Use receiver scopes to restrict which composables are valid inside a slot.

```kotlin
@Composable
fun NavigationBar(
    modifier: Modifier = Modifier,
    content: @Composable RowScope.() -> Unit,
) {
    Row(modifier = modifier.fillMaxWidth(), content = content)
}

// RowScope gives callers access to Modifier.weight(), Modifier.align(), etc.
NavigationBar {
    items.forEach { item ->
        NavigationBarItem(
            modifier = Modifier.weight(1f), // available via RowScope
            selected = item == selected,
            onClick = { onSelect(item) },
            icon = { Icon(item.icon, contentDescription = item.label) },
        )
    }
}
```

---

## 6. State Pattern: Stateless Controlled Components

### Favor `value` + `onValueChange` (state hoisting)

```kotlin
// GOOD - stateless, controlled
@Composable
fun RatingBar(
    value: Int,
    onValueChange: (Int) -> Unit,
    modifier: Modifier = Modifier,
    maxStars: Int = 5,
) {
    Row(modifier = modifier) {
        repeat(maxStars) { index ->
            IconButton(onClick = { onValueChange(index + 1) }) {
                Icon(
                    imageVector = if (index < value) Icons.Filled.Star else Icons.Outlined.Star,
                    contentDescription = "Star ${index + 1}",
                )
            }
        }
    }
}

// Caller owns and controls the state
@Composable
fun ReviewScreen() {
    var rating by remember { mutableIntStateOf(0) }
    RatingBar(value = rating, onValueChange = { rating = it })
}
```

### State holder: `{Composable}State`, annotated `@Stable`

```kotlin
@Stable
class DrawerState(
    initialValue: DrawerValue = DrawerValue.Closed,
) {
    var currentValue: DrawerValue by mutableStateOf(initialValue)
        private set

    suspend fun open() { /* animate to open */ }
    suspend fun close() { /* animate to close */ }
}
```

### Provide `remember*` factory functions

```kotlin
@Composable
fun rememberDrawerState(
    initialValue: DrawerValue = DrawerValue.Closed,
): DrawerState {
    return remember { DrawerState(initialValue) }
}

// Usage
@Composable
fun AppScaffold() {
    val drawerState = rememberDrawerState()
    ModalNavigationDrawer(
        drawerState = drawerState,
        drawerContent = { /* ... */ },
    ) {
        // ...
    }
}
```

### MUST NOT use null as sentinel for "create internal state"

```kotlin
// BAD - null means "I'll create my own state internally"
@Composable
fun SearchField(
    state: SearchFieldState? = null, // null = internal state
) {
    val actualState = state ?: remember { SearchFieldState() }
    // ...
}

// GOOD - always require explicit state via remember function
@Composable
fun SearchField(
    state: SearchFieldState = rememberSearchFieldState(),
) {
    // ...
}

@Composable
fun rememberSearchFieldState(): SearchFieldState {
    return remember { SearchFieldState() }
}
```

---

## 7. @NonRestartableComposable

Apply `@NonRestartableComposable` when the restart/skip overhead exceeds any
benefit -- typically for trivial composables that only delegate to another
composable without reading any state themselves.

```kotlin
// GOOD candidate - trivial wrapper that just forwards parameters.
// Restarting this function independently is wasteful because it reads
// no state; any recomposition must come from the parent.
@NonRestartableComposable
@Composable
fun PrimaryButton(
    onClick: () -> Unit,
    modifier: Modifier = Modifier,
    content: @Composable RowScope.() -> Unit,
) {
    Button(
        onClick = onClick,
        modifier = modifier,
        colors = ButtonDefaults.buttonColors(
            containerColor = MaterialTheme.colorScheme.primary,
        ),
        content = content,
    )
}
```

When NOT to use it:

```kotlin
// BAD candidate - reads state, benefits from smart recomposition
@Composable
fun CounterDisplay(count: State<Int>, modifier: Modifier = Modifier) {
    // Do NOT add @NonRestartableComposable here.
    // This composable reads `count` and should be independently restartable.
    Text(text = "Count: ${count.value}", modifier = modifier)
}
```

Use `@NonRestartableComposable` sparingly and only for composables that:
- Read no `State` objects directly
- Serve only as thin wrappers or delegation layers
- Would gain nothing from being independently restartable
