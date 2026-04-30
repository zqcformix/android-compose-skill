---
source_url: https://developer.android.com/develop/ui/compose/animation
volatility: medium
last_reviewed: 2026-04-30
compose_bom_verified: "2026.04.01"
---
# Jetpack Compose Animation APIs

Reference: https://developer.android.com/develop/ui/compose/animation

---

## 1. Choosing an Animation API (Decision Tree)

| Goal                          | API                                            |
|-------------------------------|------------------------------------------------|
| Show / hide                   | `AnimatedVisibility`                           |
| Switch content                | `AnimatedContent`                              |
| Size change                   | `Modifier.animateContentSize()`                |
| Single value                  | `animate*AsState`                              |
| Multiple concurrent values    | `updateTransition`                             |
| Continuous loop               | `rememberInfiniteTransition`                   |
| Lazy list item add/remove     | `Modifier.animateItem()`                       |
| Cross-screen shared elements  | `SharedTransitionLayout` + `sharedElement`     |

---

## 2. AnimatedVisibility

Animates the appearance and disappearance of content.

### Enter / Exit Transitions

| Enter            | Exit              |
|------------------|-------------------|
| `fadeIn()`       | `fadeOut()`        |
| `slideInHorizontally()` | `slideOutHorizontally()` |
| `slideInVertically()`   | `slideOutVertically()`   |
| `expandIn()`     | `shrinkOut()`     |
| `expandHorizontally()` | `shrinkHorizontally()` |
| `expandVertically()`   | `shrinkVertically()`   |
| `scaleIn()`      | `scaleOut()`       |

Combine transitions with `+`:

```kotlin
AnimatedVisibility(
    visible = visible,
    enter = fadeIn() + slideInVertically(),
    exit = fadeOut() + slideOutVertically()
)
```

### Code Example

```kotlin
@Composable
fun ExpandableCard(title: String, body: String) {
    var expanded by remember { mutableStateOf(false) }

    Card(
        modifier = Modifier
            .fillMaxWidth()
            .clickable { expanded = !expanded }
            .padding(16.dp)
    ) {
        Column(modifier = Modifier.padding(16.dp)) {
            Text(text = title, style = MaterialTheme.typography.titleMedium)

            AnimatedVisibility(
                visible = expanded,
                enter = fadeIn(animationSpec = tween(300)) + expandVertically(),
                exit = fadeOut(animationSpec = tween(300)) + shrinkVertically()
            ) {
                Text(
                    text = body,
                    modifier = Modifier.padding(top = 8.dp)
                )
            }
        }
    }
}
```

---

## 3. AnimatedContent

Animates between different composable content based on target state.

### Code Example: Counter Animation

```kotlin
@Composable
fun AnimatedCounter(count: Int) {
    AnimatedContent(
        targetState = count,
        label = "counter",
        transitionSpec = {
            if (targetState > initialState) {
                // Count up: slide up + fade in
                (slideInVertically { height -> height } + fadeIn())
                    .togetherWith(slideOutVertically { height -> -height } + fadeOut())
            } else {
                // Count down: slide down + fade in
                (slideInVertically { height -> -height } + fadeIn())
                    .togetherWith(slideOutVertically { height -> height } + fadeOut())
            }.using(SizeTransform(clip = false))
        }
    ) { targetCount ->
        Text(
            text = "$targetCount",
            style = MaterialTheme.typography.displayLarge
        )
    }
}
```

Key points:
- `transitionSpec` uses `ContentTransform` created via `togetherWith`.
- `SizeTransform` controls how the container size animates between states.
- Always provide a `label` for tooling and debugging.

---

## 4. animateContentSize()

A simple modifier that animates size changes of a composable.

### Code Example

```kotlin
@Composable
fun ExpandableText(shortText: String, fullText: String) {
    var expanded by remember { mutableStateOf(false) }

    Text(
        text = if (expanded) fullText else shortText,
        modifier = Modifier
            .clickable { expanded = !expanded }
            .animateContentSize(
                animationSpec = spring(
                    dampingRatio = Spring.DampingRatioMediumBouncy,
                    stiffness = Spring.StiffnessLow
                )
            )
            .padding(16.dp),
        overflow = TextOverflow.Ellipsis
    )
}
```

---

## 5. animate*AsState

Animates a single value when the target changes. Returns a `State` object.

### Available Variants

| Function                  | Type      |
|---------------------------|-----------|
| `animateFloatAsState`     | `Float`   |
| `animateColorAsState`     | `Color`   |
| `animateDpAsState`        | `Dp`      |
| `animateIntAsState`       | `Int`     |
| `animateSizeAsState`      | `Size`    |
| `animateOffsetAsState`    | `Offset`  |
| `animateIntOffsetAsState` | `IntOffset` |

### Animation Specs

```kotlin
// Spring (default) - physics-based
spring(
    dampingRatio = Spring.DampingRatioMediumBouncy,
    stiffness = Spring.StiffnessLow
)

// Tween - duration-based easing
tween(durationMillis = 300, easing = FastOutSlowInEasing)

// Keyframes - value at specific times
keyframes {
    durationMillis = 500
    0f at 0 using LinearEasing
    0.5f at 150 using FastOutLinearInEasing
    1f at 500
}

// Snap - immediate jump, optional delay
snap(delayMillis = 50)
```

### Code Example

```kotlin
@Composable
fun AnimatedFavoriteButton(isFavorite: Boolean, onClick: () -> Unit) {
    val scale by animateFloatAsState(
        targetValue = if (isFavorite) 1.2f else 1f,
        animationSpec = spring(
            dampingRatio = Spring.DampingRatioMediumBouncy,
            stiffness = Spring.StiffnessLow
        ),
        label = "scale"
    )
    val tint by animateColorAsState(
        targetValue = if (isFavorite) Color.Red else Color.Gray,
        animationSpec = tween(durationMillis = 300),
        label = "tint"
    )

    IconButton(onClick = onClick) {
        Icon(
            imageVector = Icons.Default.Favorite,
            contentDescription = "Favorite",
            tint = tint,
            modifier = Modifier.graphicsLayer {
                scaleX = scale
                scaleY = scale
            }
        )
    }
}
```

---

## 6. updateTransition / Transition

Manages multiple animations tied to the same state change so they stay synchronized.

### Code Example: Expanding Card with Color + Size

```kotlin
enum class CardState { Collapsed, Expanded }

@Composable
fun TransitionCard() {
    var cardState by remember { mutableStateOf(CardState.Collapsed) }
    val transition = updateTransition(targetState = cardState, label = "card")

    val cardColor by transition.animateColor(label = "color") { state ->
        when (state) {
            CardState.Collapsed -> MaterialTheme.colorScheme.surface
            CardState.Expanded -> MaterialTheme.colorScheme.primaryContainer
        }
    }
    val cardHeight by transition.animateDp(label = "height") { state ->
        when (state) {
            CardState.Collapsed -> 64.dp
            CardState.Expanded -> 200.dp
        }
    }
    val cardElevation by transition.animateDp(label = "elevation") { state ->
        when (state) {
            CardState.Collapsed -> 2.dp
            CardState.Expanded -> 8.dp
        }
    }

    Card(
        colors = CardDefaults.cardColors(containerColor = cardColor),
        elevation = CardDefaults.cardElevation(defaultElevation = cardElevation),
        modifier = Modifier
            .fillMaxWidth()
            .height(cardHeight)
            .clickable {
                cardState = if (cardState == CardState.Collapsed)
                    CardState.Expanded else CardState.Collapsed
            }
            .padding(16.dp)
    ) {
        Text(
            text = "Tap to ${if (cardState == CardState.Collapsed) "expand" else "collapse"}",
            modifier = Modifier.padding(16.dp)
        )
    }
}
```

---

## 7. InfiniteTransition

Runs animations that repeat indefinitely until the composable leaves the composition.

### Code Example: Pulsing Indicator

```kotlin
@Composable
fun PulsingDot(color: Color = MaterialTheme.colorScheme.primary) {
    val infiniteTransition = rememberInfiniteTransition(label = "pulse")

    val scale by infiniteTransition.animateFloat(
        initialValue = 0.8f,
        targetValue = 1.2f,
        animationSpec = infiniteRepeatable(
            animation = tween(durationMillis = 800, easing = FastOutSlowInEasing),
            repeatMode = RepeatMode.Reverse
        ),
        label = "scale"
    )
    val alpha by infiniteTransition.animateFloat(
        initialValue = 0.4f,
        targetValue = 1f,
        animationSpec = infiniteRepeatable(
            animation = tween(durationMillis = 800, easing = FastOutSlowInEasing),
            repeatMode = RepeatMode.Reverse
        ),
        label = "alpha"
    )

    Box(
        modifier = Modifier
            .size(24.dp)
            .graphicsLayer {
                scaleX = scale
                scaleY = scale
                this.alpha = alpha
            }
            .background(color = color, shape = CircleShape)
    )
}
```

### RepeatMode

- `RepeatMode.Reverse` - animates back and forth between initial and target values.
- `RepeatMode.Restart` - snaps back to initial value and replays forward.

---

## 8. Shared Element Transitions

Animate elements that persist visually across navigation destinations.

> **Stable since Compose Animation 1.10 / BOM 2025.12.00.** `SharedTransitionLayout`,
> `SharedTransitionScope`, `sharedElement`, `sharedBounds`, and
> `rememberSharedContentState` are no longer experimental — no opt-in annotation is
> required, and the API surface is committed to backward compatibility.

### Setup

Wrap your navigation host in `SharedTransitionLayout` and pass the `SharedTransitionScope` and `AnimatedContentScope` to screens.

```kotlin
SharedTransitionLayout {
    NavHost(navController = navController, startDestination = "list") {
        composable("list") {
            ListScreen(
                onItemClick = { id -> navController.navigate("detail/$id") },
                sharedTransitionScope = this@SharedTransitionLayout,
                animatedContentScope = this@composable
            )
        }
        composable("detail/{id}") { backStackEntry ->
            DetailScreen(
                id = backStackEntry.arguments?.getString("id") ?: "",
                sharedTransitionScope = this@SharedTransitionLayout,
                animatedContentScope = this@composable
            )
        }
    }
}
```

### Applying Shared Elements

Use `sharedElement` modifier with matching keys on both screens:

```kotlin
// In ListScreen
Image(
    painter = painterResource(item.imageRes),
    contentDescription = null,
    modifier = Modifier
        .sharedElement(
            state = sharedTransitionScope.rememberSharedContentState(
                key = "image-${item.id}"
            ),
            animatedVisibilityScope = animatedContentScope
        )
        .size(80.dp)
        .clip(RoundedCornerShape(8.dp))
)

// In DetailScreen - same key
Image(
    painter = painterResource(item.imageRes),
    contentDescription = null,
    modifier = Modifier
        .sharedElement(
            state = sharedTransitionScope.rememberSharedContentState(
                key = "image-${item.id}"
            ),
            animatedVisibilityScope = animatedContentScope
        )
        .fillMaxWidth()
        .height(300.dp)
)
```

### animateBoundsModifier

Use `Modifier.sharedBounds()` for containers where the content changes but the bounds should animate smoothly between screens (e.g., a card becoming a full-screen detail).

### Newer Shared-Transition APIs (Compose Animation 1.10+)

Refinements introduced alongside the stabilization in BOM 2025.12.00:

- **`SharedContentConfig.isEnabled`** — toggle a shared element's matching at
  runtime without rebuilding the call site:
  `rememberSharedContentState(key = ..., config = SharedContentConfig(isEnabled = featureFlag))`.
- **`Modifier.skipToLookaheadPosition()`** — reveal-style transitions where the
  content jumps to its final lookahead position while the bounds animate around
  it: `Modifier.sharedBounds(...).skipToLookaheadPosition()`.
- **`prepareTransitionWithInitialVelocity(...)`** — start a shared transition
  with an initial velocity carried over from a gesture, for fling-driven
  hand-offs:
  `sharedTransitionScope.prepareTransitionWithInitialVelocity(velocity = dragVelocity)`.
- **Translucent veil / scrim on `EnterTransition` / `ExitTransition`** — built-in
  alpha-veil support smooths visual hand-off when the source and target overlap
  briefly during the transition (configured on the enter/exit specs passed to
  `sharedElement`/`sharedBounds`).

See https://developer.android.com/develop/ui/compose/animation/shared-elements
and the release notes at
https://developer.android.com/jetpack/androidx/releases/compose-animation.

### Visual Debugging (1.11+)

Compose Animation **1.11** introduces a visual-debugging composable,
`androidx.compose.animation.LookaheadAnimationVisualDebugging`, which overlays
target bounds, animation trajectories, and shared-element match counts on top
of any `LookaheadScope` (including `SharedTransitionLayout`). It is a quick way
to confirm that two shared-element call sites are actually matching, and to see
where lookahead-driven bounds animations are heading.

```kotlin
import androidx.compose.animation.LookaheadAnimationVisualDebugging

LookaheadAnimationVisualDebugging {
    SharedTransitionLayout {
        NavHost(/* ... */)
    }
}
```

> **Debug only.** Wire this behind `BuildConfig.DEBUG` (or a debug-only flavor
> source set) so it is never compiled into release builds — the overlay draws
> extra passes and is not intended for shipping UI.

---

## 9. Modifier.animateItem()

Animates item placement changes in `LazyColumn`, `LazyRow`, and `LazyGrid`.

### Requirements

- Each item **must** have a stable `key`.
- Apply `Modifier.animateItem()` to each item composable.

### Code Example

```kotlin
@Composable
fun ReorderableList(items: List<String>) {
    LazyColumn {
        items(items, key = { it }) { item ->
            Text(
                text = item,
                modifier = Modifier
                    .animateItem(
                        fadeInSpec = tween(durationMillis = 250),
                        placementSpec = spring(
                            dampingRatio = Spring.DampingRatioMediumBouncy,
                            stiffness = Spring.StiffnessLow
                        ),
                        fadeOutSpec = tween(durationMillis = 250)
                    )
                    .fillMaxWidth()
                    .padding(16.dp)
            )
        }
    }
}
```

---

## 10. Testing Animations

Use `ComposeTestRule` to control animation timing deterministically.

### Code Example

```kotlin
@get:Rule
val composeTestRule = createComposeRule()

@Test
fun animatedVisibility_showsContent_afterAnimation() {
    var visible by mutableStateOf(false)

    composeTestRule.setContent {
        AnimatedVisibility(visible = visible) {
            Text("Hello", modifier = Modifier.testTag("text"))
        }
    }

    // Content should not exist initially
    composeTestRule.onNodeWithTag("text").assertDoesNotExist()

    // Trigger visibility change
    visible = true

    // Advance the clock past the animation duration
    composeTestRule.mainClock.advanceTimeBy(500)

    // Content should now be visible
    composeTestRule.onNodeWithTag("text").assertIsDisplayed()
}

@Test
fun animatedCounter_displaysTargetValue() {
    var count by mutableStateOf(0)

    composeTestRule.setContent {
        AnimatedCounter(count = count)
    }

    composeTestRule.onNodeWithText("0").assertIsDisplayed()

    count = 5
    composeTestRule.mainClock.advanceTimeBy(1000)

    composeTestRule.onNodeWithText("5").assertIsDisplayed()
}
```

### Key Testing APIs

- `composeTestRule.mainClock.advanceTimeBy(millis)` - advance animation clock.
- `composeTestRule.mainClock.autoAdvance = false` - pause automatic clock advancement for frame-by-frame control.
- `composeTestRule.waitForIdle()` - wait until all recompositions and animations settle.
