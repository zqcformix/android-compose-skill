---
source_url: https://developer.android.com/develop/ui/compose/performance/stability
volatility: high
last_reviewed: 2026-04-30
compose_bom_verified: "2026.04.01"
---
# Compose Stability System

Reference: https://developer.android.com/develop/ui/compose/performance/stability

## What Is Stability?

Compose can **skip recomposition** of a composable when all its inputs are stable
and unchanged since the last composition. Skipping avoids re-executing the
composable body and all composables it calls.

A type is considered **stable** when it satisfies these three conditions:

1. `equals()` for two instances will always return the same result for the same
   pair of instances (consistency).
2. If a public property changes, Composition is notified (through Compose
   `State`).
3. All public properties are themselves stable.

Common stable types out of the box:

- All primitive types (`Int`, `Float`, `Boolean`, `Char`, etc.)
- `String`
- All function types (lambdas)
- `MutableState` / `State` from Compose runtime
- `@Immutable` or `@Stable` annotated types

Types the compiler treats as **unstable** by default:

- Read-only collection interfaces (`List`, `Map`, `Set` from kotlin stdlib) — the compiler can't prove the runtime impl is immutable, so they're treated as unstable
- Classes with `var` properties without `State` backing
- Types from external modules not compiled with the Compose compiler

---

## Strong Skipping Mode (Default in Kotlin 2.0.20+)

Starting with Kotlin **2.0.20**, **Strong Skipping is on by default, fully
stable, and production-ready** in the Compose compiler plugin (now bundled with
Kotlin via `org.jetbrains.kotlin.plugin.compose`). It is no longer experimental,
no longer requires an opt-in compiler flag, and no longer needs the legacy
`enableStrongSkippingMode = true` switch. It relaxes the stability requirements
so that virtually every restartable composable becomes skippable.

`@Stable` and `@Immutable`, together with the Compose Compiler Metrics, retain
**exactly the same semantics** as before — but the old pain point of "any
unstable parameter forces recomposition" is now substantially mitigated:
unstable params fall back to referential (`===`) equality and lambdas are
auto-memoized, so most composables skip without manual stability work.

### Behavior Changes

| Parameter kind | Comparison strategy |
|----------------|---------------------|
| **Stable** params | `equals()` (object equality) |
| **Unstable** params | `===` (instance/referential equality) |
| **Lambdas** | Auto-memoized via `remember` keyed on captures |

```kotlin
// With Strong Skipping, this composable IS skippable even though
// `items` is List<String> (unstable).
@Composable
fun ItemList(items: List<String>, onItemClick: (String) -> Unit) {
    LazyColumn {
        items(items, key = { it }) { item ->
            Text(
                text = item,
                modifier = Modifier.clickable { onItemClick(item) }
            )
        }
    }
}
```

Because `items` is unstable, Compose uses `===`. If the caller passes the exact
same `List` instance, recomposition is skipped. If a new list instance is created
(even with identical contents), the composable **will** recompose.

### Lambda Memoization

All lambdas passed to composables are automatically wrapped in `remember`:

```kotlin
// The compiler effectively transforms this:
Button(onClick = { viewModel.submit() }) { Text("Submit") }

// Into something like:
Button(
    onClick = remember(viewModel) { { viewModel.submit() } }
) { Text("Submit") }
```

### Opting Out

```kotlin
// Prevent a composable from being skipped
@NonSkippableComposable
@Composable
fun AlwaysRecompose(data: SomeUnstableType) {
    // This composable will never be skipped
}

// Prevent a lambda from being memoized
Button(onClick = @DontMemoize { viewModel.submit() }) {
    Text("Submit")
}
```

### APK Size Impact

Strong Skipping adds approximately **4 kB** to the APK — negligible for any app.

---

## @Stable and @Immutable Annotations

### @Immutable

A promise that **all public properties will never change** after construction:

```kotlin
@Immutable
data class UiColors(
    val primary: Color,
    val secondary: Color,
    val background: Color,
)

@Composable
fun ThemedCard(colors: UiColors, content: @Composable () -> Unit) {
    Card(colors = CardDefaults.cardColors(containerColor = colors.background)) {
        content()
    }
}
```

Use `@Immutable` when the class is truly immutable — all `val` properties of
stable types, no mutable internal state.

### @Stable

A promise that properties **may change, but changes are always notified** via
Compose snapshot state:

```kotlin
@Stable
class CounterState(initialCount: Int = 0) {
    var count by mutableStateOf(initialCount)
        private set

    fun increment() { count++ }
    fun decrement() { count-- }
}

@Composable
fun Counter(state: CounterState) {
    Row(verticalAlignment = Alignment.CenterVertically) {
        IconButton(onClick = { state.decrement() }) { Text("-") }
        Text("${state.count}")
        IconButton(onClick = { state.increment() }) { Text("+") }
    }
}
```

### When to Use Each

| Annotation | Use when | Example |
|------------|----------|---------|
| `@Immutable` | All properties are `val` and never mutated | Data classes for UI models |
| `@Stable` | Has mutable state backed by `mutableStateOf` | State-holder classes |

Even with Strong Skipping enabled, these annotations provide value:

- Stable params are compared with `equals()` instead of `===`, meaning a new
  instance with the same data **will** skip recomposition.
- They serve as documentation of the class's contract.
- They are cheap insurance with zero runtime cost.

---

## Fixing Stability Issues (Ordered by Recommendation)

### 1. Strong Skipping (Default — No Action Required)

With Kotlin 2.0.20+ and the matching Compose compiler, Strong Skipping is on by
default and stable; new projects do **not** need to enable anything. Disabling
it is rarely useful (e.g., to reproduce legacy behavior during migration):

```kotlin
// build.gradle.kts
// Strong Skipping is on by default. Disabling is rarely needed.
composeCompiler {
    featureFlags = setOf(ComposeFeatureFlag.StrongSkipping.disabled())
}
```

The pre-2.0.20 helper `enableStrongSkippingMode = true` is deprecated and only
relevant to projects still pinned to an older Kotlin version.

### 2. Make Classes Immutable

The simplest structural fix — use `val` properties and immutable types:

```kotlin
// BEFORE: unstable (var property)
data class UserProfile(
    var name: String,
    var avatarUrl: String,
)

// AFTER: stable (all val, all stable types)
data class UserProfile(
    val name: String,
    val avatarUrl: String,
)
```

### 3. Use kotlinx.collections.immutable

Standard Kotlin collections (`List`, `Set`, `Map`) are interfaces that could be
backed by mutable implementations, so the Compose compiler treats them as
unstable.

```kotlin
// build.gradle.kts
dependencies {
    implementation("org.jetbrains.kotlinx:kotlinx-collections-immutable:0.4.0")
}
```

```kotlin
import kotlinx.collections.immutable.ImmutableList
import kotlinx.collections.immutable.persistentListOf
import kotlinx.collections.immutable.toImmutableList

@Composable
fun TagRow(tags: ImmutableList<String>) {
    LazyRow {
        items(tags) { tag ->
            AssistChip(onClick = {}, label = { Text(tag) })
        }
    }
}

// Usage at call site
val tags = listOf("Kotlin", "Compose", "Android").toImmutableList()
TagRow(tags = tags)
```

`ImmutableList` and `PersistentList` are both marked `@Immutable` in the
library, so the Compose compiler treats them as stable.

### 4. @Stable / @Immutable Annotations

When you control the class but cannot make it fully immutable:

```kotlin
// External data that won't change once fetched
@Immutable
data class Article(
    val id: Long,
    val title: String,
    val body: String,
    val tags: List<String>,   // still a List, but we promise it won't change
)
```

**Warning**: These annotations are a contract. Violating the contract (mutating
an `@Immutable` object) causes subtle bugs where the UI does not update.

### 5. Stability Configuration File

For types you cannot annotate (third-party libraries, generated code):

```
// stability_config.conf

// Treat java.time types as stable
java.time.LocalDate
java.time.Instant
java.time.ZonedDateTime

// Single-segment wildcard (one package level)
java.time.*

// Double-wildcard — includes all sub-packages
com.datalayer.**

// Generic type form — match by type-parameter shape
com.example.GenericClass<*,_>

// Treat all kotlinx.datetime types as stable
kotlinx.datetime.*

// Common third-party types
com.google.protobuf.Timestamp
```

Partial matches like `*ClassName` (ProGuard-style) are NOT supported.

```kotlin
// build.gradle.kts
composeCompiler {
    stabilityConfigurationFile =
        rootProject.layout.projectDirectory.file("stability_config.conf")
}
```

Each line in the file is a fully qualified class name or a wildcard pattern. All
listed types are treated as stable by the compiler.

### 6. Wrapper Classes for Multi-Module Projects

When a type comes from a non-Compose module and you cannot add the config file:

```kotlin
@Immutable
data class StableHolder<T>(val value: T)

// Usage
@Composable
fun ProfileScreen(user: StableHolder<ExternalUser>) {
    Text(user.value.name)
}
```

This is a last resort — prefer the stability config file when possible.

---

## Compiler Reports

Enable reports to inspect how the compiler classifies your composables and types.

### Configuration

```kotlin
// build.gradle.kts
composeCompiler {
    reportsDestination = layout.buildDirectory.dir("compose_reports")
}
```

### Output Files

After building, three files are generated per module:

| File | Contents |
|------|----------|
| `<module>-classes.txt` | Stability of each class |
| `<module>-composables.txt` | Detailed composable signatures with stability |
| `<module>-composables.csv` | Machine-readable composable data |

### Reading the Reports

```
// Example from composables.txt
restartable skippable scheme("[androidx.compose.ui.UiComposable]") fun ItemCard(
  stable title: String
  stable subtitle: String
  unstable items: List<String>
  stable onItemClick: Function1<String, Unit>
)
```

Key terminology:

- **restartable**: Compose can restart (recompose) this composable.
- **skippable**: Compose can skip this composable if inputs are unchanged.
- **stable**: Parameter type satisfies the stability contract.
- **unstable**: Parameter type does not satisfy the stability contract.
- **@static**: Parameter is known at compile time and never changes.

A composable that is `restartable` but NOT `skippable` has at least one unstable
parameter (prior to Strong Skipping).

### Important Caveat

Only investigate compiler reports when you are experiencing **actual performance
issues**. Enabling reports and chasing every "unstable" annotation is premature
optimization. Measure first with the Layout Inspector recomposition counter or
Compose tracing in a system trace.

---

## When NOT to Optimize Stability

Not every unstable parameter needs fixing. Skip stability work when:

### The Composable Recomposes Infrequently

If a composable only recomposes on user navigation or rare events, skipping
provides no meaningful benefit.

### It Only Calls Other Skippable Composables

If a composable's body only calls skippable children, those children will skip
themselves. The parent "recomposing" is nearly free — it just re-evaluates the
function call arguments.

```kotlin
// Even if ContactCard recomposes, Text and Icon are skippable
// and will skip themselves if their inputs haven't changed.
@Composable
fun ContactCard(contact: Contact) {
    Row {
        Icon(imageVector = Icons.Default.Person, contentDescription = null)
        Text(text = contact.name)
        Text(text = contact.email)
    }
}
```

### Many Parameters with Expensive equals()

If making a type stable means Compose calls an expensive `equals()` on every
recomposition, the cost of comparison may exceed the cost of recomposing:

```kotlin
// If LargeDataSet.equals() is O(n) with thousands of items,
// forcing stability may HURT performance.
data class LargeDataSet(val items: List<ComplexItem>) // O(n) equals
```

### Trivial Wrapper Composables

For composables that do nothing but delegate, use `@NonRestartableComposable` to
avoid the overhead of restart tracking entirely:

```kotlin
@NonRestartableComposable
@Composable
fun PrimaryButton(
    text: String,
    onClick: () -> Unit,
    modifier: Modifier = Modifier,
) {
    Button(onClick = onClick, modifier = modifier) {
        Text(text)
    }
}
```

This removes the restart scope overhead (a small saving per composable instance).
Use it for leaf composables that simply forward to a single child.
