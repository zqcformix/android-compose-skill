---
source_url: https://developer.android.com/develop/ui/compose/custom-modifiers
# also: https://developer.android.com/develop/ui/compose/modifiers
volatility: high
last_reviewed: 2026-04-30
compose_bom_verified: "2026.04.01"
---
# Jetpack Compose Modifier System

Reference for Modifier ordering, conventions, custom modifiers, and the Modifier.Node API.

---

## 1. Modifier Ordering

Modifiers are applied sequentially, with the **first modifier wrapping outermost**. Think of
each modifier as a layer around the composable, applied from outside in.

`padding().background()` is NOT the same as `background().padding()`:

```kotlin
// Padding OUTSIDE the background — background touches the content edge
Box(
    modifier = Modifier
        .padding(16.dp)       // outer: inset from parent
        .background(Color.Red) // inner: fills remaining area
        .size(100.dp)
)

// Background OUTSIDE the padding — background extends under the padding
Box(
    modifier = Modifier
        .background(Color.Red) // outer: fills full area including padding
        .padding(16.dp)        // inner: shrinks content area
        .size(100.dp)
)
```

Visual model (first modifier = outermost layer):

```
Modifier.padding(16.dp).background(Color.Red).size(100.dp)

┌─────────────────────────┐
│ padding (16dp)          │
│  ┌───────────────────┐  │
│  │ background (Red)  │  │
│  │  ┌─────────────┐  │  │
│  │  │ size 100dp  │  │  │
│  │  └─────────────┘  │  │
│  └───────────────────┘  │
└─────────────────────────┘
```

Clickable area follows the same principle:

```kotlin
// clickable covers the padded area
Modifier
    .clickable { onClick() }
    .padding(16.dp)

// clickable covers only the content (not the padding)
Modifier
    .padding(16.dp)
    .clickable { onClick() }
```

---

## 2. Parameter Conventions

### Single modifier parameter, first optional parameter

Every composable that emits UI should accept exactly **one** `Modifier` parameter named
`modifier`, defaulting to `Modifier` (the empty companion).

**Convention**: a `modifier` parameter goes as the **first optional parameter** (after
required parameters), and **before any trailing `@Composable () -> Unit` content lambda**.
In practice this means it's the last positional parameter when there's no content lambda,
or the second-to-last when there is one.

```kotlin
// GOOD — no content lambda: modifier is the last positional parameter
@Composable
fun CustomCard(
    title: String,                 // required
    modifier: Modifier = Modifier, // first optional
    subtitle: String = "",
) { /* ... */ }

// GOOD — with trailing content lambda: modifier is second-to-last
@Composable
fun CustomCard(
    title: String,                          // required
    modifier: Modifier = Modifier,          // first optional
    subtitle: String = "",
    content: @Composable () -> Unit,        // trailing lambda last
) { /* ... */ }

// BAD — modifier is not first optional parameter
@Composable
fun CustomCard(
    title: String,
    subtitle: String = "",
    modifier: Modifier = Modifier, // wrong position
) { /* ... */ }
```

### Apply to the root-most layout, chain AFTER received modifier

Always apply the received `modifier` to the outermost layout, and chain any additional
modifiers **after** it — never before.

```kotlin
// GOOD — caller's modifier outermost, internal modifiers chained after
@Composable
fun CustomCard(title: String, modifier: Modifier = Modifier) {
    Column(
        modifier = modifier
            .clip(RoundedCornerShape(12.dp))
            .background(MaterialTheme.colorScheme.surface)
            .padding(16.dp)
    ) {
        Text(title)
    }
}

// BAD — internal modifiers applied before caller's modifier
@Composable
fun CustomCard(title: String, modifier: Modifier = Modifier) {
    Column(
        modifier = Modifier
            .clip(RoundedCornerShape(12.dp))  // caller cannot override position/size
            .then(modifier)                    // modifier in wrong position
            .padding(16.dp)
    ) {
        Text(title)
    }
}
```

### Never have multiple modifier parameters

A composable must NOT expose separate modifiers for child elements. This leaks internal
structure and creates a fragile API.

```kotlin
// BAD — multiple modifier parameters
@Composable
fun FancyRow(
    modifier: Modifier = Modifier,
    rowModifier: Modifier = Modifier,     // violation
    contentModifier: Modifier = Modifier, // violation
) { /* ... */ }

// GOOD — single modifier, internal layout is an implementation detail
@Composable
fun FancyRow(modifier: Modifier = Modifier) {
    Row(modifier = modifier) {
        // internal children manage their own modifiers
    }
}
```

---

## 3. Three Approaches to Custom Modifiers

### Approach A: Chain Existing Modifiers (Simplest)

Combine built-in modifiers into a reusable extension function.

```kotlin
fun Modifier.cardStyle(): Modifier =
    this
        .clip(RoundedCornerShape(12.dp))
        .background(Color.White)
        .border(1.dp, Color.LightGray, RoundedCornerShape(12.dp))
        .padding(16.dp)

// Usage
Box(modifier = Modifier.fillMaxWidth().cardStyle())
```

### Approach B: Composable Modifier Factory

Use when the modifier needs access to `CompositionLocal` values or animation state.
Returns a `Modifier` from a `@Composable` context.

```kotlin
@Composable
fun Modifier.fadeIn(visible: Boolean): Modifier {
    val alpha by animateFloatAsState(
        targetValue = if (visible) 1f else 0f,
        animationSpec = tween(300),
        label = "fadeAlpha"
    )
    return this.graphicsLayer { this.alpha = alpha }
}

// Usage inside a @Composable
Text("Hello", modifier = Modifier.fadeIn(isVisible))
```

### Approach C: Modifier.Node API (Recommended for Custom Behavior)

The most performant approach for custom drawing, layout, semantics, or input handling.
See section 4 below.

---

## 4. Modifier.Node API (Recommended)

The Modifier.Node API has three parts:

1. **`Modifier.Node`** — holds logic and mutable state; long-lived, reused across recompositions.
2. **`ModifierNodeElement`** — stateless data class that creates/updates the node; must implement `equals` and `hashCode`.
3. **Extension function** — the public API that returns the element.

### Node Types

| Interface                            | Purpose                                            |
|--------------------------------------|----------------------------------------------------|
| `DrawModifierNode`                   | Custom drawing (canvas)                            |
| `LayoutModifierNode`                 | Custom measurement/placement                       |
| `SemanticsModifierNode`              | Accessibility semantics                            |
| `PointerInputModifierNode`           | Gesture / touch handling                           |
| `GlobalPositionAwareModifierNode`    | React to position changes                          |
| `LayoutAwareModifierNode`            | React to local coordinates / placement events      |
| `MeasuredSizeAwareModifierNode`      | React only to remeasurement (1.11+, lighter than `LayoutAwareModifierNode.onRemeasured`) |
| `CompositionLocalConsumerModifierNode` | Read `CompositionLocal` values from a node       |
| `ObserverModifierNode`               | Observe snapshot state changes                     |
| `DelegatingNode`                     | Compose multiple node behaviors via delegation     |
| `TraversableNode`                    | Find/visit ancestor or descendant nodes of same type |
| `ParentDataModifierNode`             | Provide parent data for layout                     |

> **1.11+**: when you only need to react on remeasurement (the previous approach was to extend `LayoutAwareModifierNode` and override `onRemeasured()`), use `MeasuredSizeAwareModifierNode` instead — it is lighter weight than `LayoutAwareModifierNode.onRemeasured`.
>
> ```kotlin
> import androidx.compose.ui.node.MeasuredSizeAwareModifierNode
> ```

### Lifecycle and invalidation

Every `Modifier.Node` has lifecycle callbacks: `onAttach()` runs when the node is
attached to the layout tree, `onReset()` runs when a node is reused with new data, and
`coroutineScope` is available for launching node-scoped coroutines (cancelled on detach).

By default, a node is auto-invalidated when its element's `equals` reports a change.
You can opt out with `shouldAutoInvalidate = false` and trigger redraws/measures
manually via `invalidateDraw()` and `invalidateMeasurement()`.

### Example: Custom Circle Background

```kotlin
// 1. The Node — holds state and drawing logic
private class CircleBackgroundNode(
    var color: Color,
) : Modifier.Node(), DrawModifierNode {

    override fun ContentDrawScope.draw() {
        drawCircle(
            color = color,
            radius = size.minDimension / 2f,
        )
        drawContent() // draw the wrapped content on top
    }
}

// 2. The Element — creates and updates the node
private data class CircleBackgroundElement(
    val color: Color,
) : ModifierNodeElement<CircleBackgroundNode>() {

    override fun create() = CircleBackgroundNode(color)

    override fun update(node: CircleBackgroundNode) {
        node.color = color
    }

    // data class auto-generates equals/hashCode
}

// 3. Public factory extension
fun Modifier.circleBackground(color: Color): Modifier =
    this then CircleBackgroundElement(color)

// Usage
Icon(
    imageVector = Icons.Default.Check,
    contentDescription = null,
    modifier = Modifier
        .size(48.dp)
        .circleBackground(Color.Green)
        .padding(8.dp),
)
```

### LayoutModifierNode Example

```kotlin
private class VerticalPaddingNode(
    var top: Dp,
    var bottom: Dp,
) : Modifier.Node(), LayoutModifierNode {

    override fun MeasureScope.measure(
        measurable: Measurable,
        constraints: Constraints,
    ): MeasureResult {
        val topPx = top.roundToPx()
        val bottomPx = bottom.roundToPx()
        val placeable = measurable.measure(
            constraints.offset(vertical = -(topPx + bottomPx))
        )
        return layout(placeable.width, placeable.height + topPx + bottomPx) {
            placeable.placeRelative(0, topPx)
        }
    }
}
```

---

## 5. `Modifier.composed { }` — No Longer Recommended

> **Warning — `composed { }` is no longer recommended.** Due to its per-call
> recomposition cost and lack of skipping, `Modifier.composed { }` should not be
> used for new custom modifiers. The preferred path is the **three-part
> `Modifier.Node` + `ModifierNodeElement` pattern** (see [Section 4](#4-modifiernode-api-recommended)
> above): a node class holding state/behavior, a `ModifierNodeElement` data class
> creating/updating the node, and a public factory extension `fun Modifier.foo() = this then FooElement(...)`.
> The example below is preserved for migration reference only — do not use it as a template.

`Modifier.composed { }` is not formally deprecated, but it's discouraged. The
`Modifier.Node` API is the recommended path for custom modifiers because it avoids
per-call recomposition and integrates with the layout/draw pipeline more efficiently:

- **Nodes are reused** across recompositions — no per-composition allocation.
- **Skipping** — nodes are only updated when inputs change (via `equals` on the element).
- **Fine-grained invalidation** — only the affected phase (draw, layout, semantics) is
  invalidated, not the entire modifier chain.

Composable modifier factories (Approach B in section 3) remain acceptable when you need
state or `CompositionLocal` access from a `@Composable` context.

### Migration Example

```kotlin
// BEFORE — composed (discouraged)
fun Modifier.drawRedCircle(): Modifier = composed {
    val color = MaterialTheme.colorScheme.error
    drawBehind {
        drawCircle(color = color, radius = size.minDimension / 2f)
    }
}

// AFTER — Modifier.Node (recommended)
private class RedCircleNode(
    var color: Color,
) : Modifier.Node(), DrawModifierNode {
    override fun ContentDrawScope.draw() {
        drawCircle(color = color, radius = size.minDimension / 2f)
        drawContent()
    }
}

private data class RedCircleElement(
    val color: Color,
) : ModifierNodeElement<RedCircleNode>() {
    override fun create() = RedCircleNode(color)
    override fun update(node: RedCircleNode) { node.color = color }
}

// Composable factory to access CompositionLocals
@Composable
fun Modifier.drawRedCircle(): Modifier {
    val color = MaterialTheme.colorScheme.error
    return this then RedCircleElement(color)
}
```

---

## 6. Layout-Scoped Modifiers

Some modifiers are only available within specific layout scopes. The layout passes its scope
interface as the receiver of the `content` lambda.

```kotlin
Row {
    // `this` is RowScope — weight() is available
    Text("Left", modifier = Modifier.weight(1f))
    Text("Right", modifier = Modifier.weight(2f))
}

Column {
    // `this` is ColumnScope — weight() is available
    Box(modifier = Modifier.weight(1f).fillMaxWidth())
    Box(modifier = Modifier.weight(1f).fillMaxWidth())
}

Box {
    // `this` is BoxScope — align() is available
    Text("Center", modifier = Modifier.align(Alignment.Center))
    Icon(
        Icons.Default.Close,
        contentDescription = "Close",
        modifier = Modifier.align(Alignment.TopEnd),
    )
}
```

The `@LayoutScopeMarker` annotation prevents accidentally using a parent scope's modifiers
inside a nested layout:

```kotlin
Row {
    Column {
        // this.weight() refers to ColumnScope.weight, not RowScope.weight
        // To use RowScope.weight, you must capture it explicitly:
        // val rowScope = this@Row
    }
}
```

---

## 7. Common Modifier Patterns

### Extract complex chains into extension functions

```kotlin
fun Modifier.primaryButton(): Modifier =
    this
        .fillMaxWidth()
        .height(56.dp)
        .clip(RoundedCornerShape(28.dp))
        .background(Color(0xFF6200EE))
        .padding(horizontal = 24.dp)

fun Modifier.elevatedCard(): Modifier =
    this
        .shadow(4.dp, RoundedCornerShape(12.dp))
        .clip(RoundedCornerShape(12.dp))
        .background(Color.White)
        .padding(16.dp)
```

### Conditional modifiers with then()

Use `Modifier.then()` or an `if` expression to apply modifiers conditionally.

```kotlin
fun Modifier.conditional(
    condition: Boolean,
    ifTrue: Modifier.() -> Modifier,
): Modifier = if (condition) then(Modifier.ifTrue()) else this

// Usage
Modifier
    .fillMaxWidth()
    .conditional(isSelected) {
        border(2.dp, Color.Blue, RoundedCornerShape(8.dp))
    }
```

Simpler inline approach:

```kotlin
Box(
    modifier = Modifier
        .fillMaxWidth()
        .then(
            if (isHighlighted) Modifier.background(Color.Yellow)
            else Modifier
        )
        .padding(8.dp)
)
```

### Avoid creating new Modifier instances in recomposition hot paths

```kotlin
// BAD — allocates a new Modifier on every recomposition
@Composable
fun MyItem(selected: Boolean) {
    val mod = if (selected) Modifier.background(Color.Blue) else Modifier
    Box(modifier = mod.padding(8.dp))
}

// GOOD — use remember or hoist the modifier
@Composable
fun MyItem(selected: Boolean) {
    val selectionModifier = remember(selected) {
        if (selected) Modifier.background(Color.Blue) else Modifier
    }
    Box(modifier = selectionModifier.padding(8.dp))
}
```

---

## 8. New Convenience Modifiers in 1.11

Compose UI 1.11.0 (BOM 2026.04.01) introduces two commonly used convenience modifiers that avoid hand-rolling equivalent behavior.

### `Modifier.visible`

Reserves space without drawing — preserves layout size but makes the content invisible, similar to a View's `INVISIBLE` (as opposed to `View.GONE` or conditional rendering, which collapse the layout).

```kotlin
fun Modifier.visible(visible: Boolean): Modifier
```

```kotlin
Box(modifier = Modifier.size(48.dp).visible(isLoaded))
```

### `Modifier.scrollIndicator`

Displays a scroll indicator (scrollbar) on a scrollable container, bound to a scrollable state such as `ScrollState` or `LazyListState`.

```kotlin
fun Modifier.scrollIndicator(state: ScrollableState): Modifier
```

```kotlin
val listState = rememberLazyListState()
LazyColumn(
    state = listState,
    modifier = Modifier.scrollIndicator(listState),
) { /* items */ }
```
