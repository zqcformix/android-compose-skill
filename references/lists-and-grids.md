---
source_url: https://developer.android.com/develop/ui/compose/lists
volatility: high
last_reviewed: 2026-04-30
compose_bom_verified: "2026.04.01"
---
# Lazy Lists and Grids in Jetpack Compose

Reference: https://developer.android.com/develop/ui/compose/lists

---

## 1. LazyColumn / LazyRow Basics

`LazyColumn` and `LazyRow` only compose and lay out currently visible items, similar to `RecyclerView` but with a declarative API.

### LazyListScope DSL

- `item { }` -- single item
- `items(count) { index -> }` -- multiple items by count
- `items(list) { element -> }` -- multiple items from a collection
- `itemsIndexed(list) { index, element -> }` -- items with index access

```kotlin
@Composable
fun MessageList(messages: List<Message>) {
    LazyColumn {
        // Single header item
        item {
            Text(
                text = "Messages",
                style = MaterialTheme.typography.headlineMedium,
                modifier = Modifier.padding(16.dp),
            )
        }

        // List of messages
        items(
            items = messages,
            key = { it.id },
        ) { message ->
            MessageRow(message)
        }

        // Footer with index access
        itemsIndexed(messages) { index, message ->
            Text("${index + 1}. ${message.text}")
        }
    }
}
```

---

## 2. LazyVerticalGrid / LazyHorizontalGrid / LazyVerticalStaggeredGrid

### Grid Cell Strategies

- `GridCells.Fixed(count)` -- exact number of columns/rows
- `GridCells.Adaptive(minSize)` -- as many columns as fit, each at least `minSize`
- `GridCells.FixedSize(size)` -- columns of exact size, remaining space distributed

### Custom Column Spans

Use `span` parameter inside `item` or `items` to make an item span multiple columns.

```kotlin
@Composable
fun PhotoGrid(photos: List<Photo>) {
    LazyVerticalGrid(
        columns = GridCells.Adaptive(minSize = 128.dp),
        contentPadding = PaddingValues(8.dp),
        horizontalArrangement = Arrangement.spacedBy(8.dp),
        verticalArrangement = Arrangement.spacedBy(8.dp),
    ) {
        // Full-width header spanning all columns
        item(span = { GridItemSpan(maxLineSpan) }) {
            Text(
                text = "Photo Gallery",
                style = MaterialTheme.typography.headlineMedium,
                modifier = Modifier.padding(8.dp),
            )
        }

        items(
            items = photos,
            key = { it.id },
        ) { photo ->
            AsyncImage(
                model = photo.url,
                contentDescription = photo.description,
                contentScale = ContentScale.Crop,
                modifier = Modifier
                    .fillMaxWidth()
                    .aspectRatio(1f)
                    .clip(RoundedCornerShape(8.dp)),
            )
        }
    }
}
```

### Staggered Grid

`LazyVerticalStaggeredGrid` allows items with different heights (e.g., Pinterest-style layout).

```kotlin
LazyVerticalStaggeredGrid(
    columns = StaggeredGridCells.Adaptive(150.dp),
    contentPadding = PaddingValues(8.dp),
    horizontalArrangement = Arrangement.spacedBy(8.dp),
    verticalItemSpacing = 8.dp,
) {
    items(photos, key = { it.id }) { photo ->
        PhotoCard(photo) // Each card can have a different height
    }
}
```

---

## 3. Stable Keys (Critical)

Always provide `key` to help Compose identify items across recompositions. Keys must be unique within the list.

### Why Keys Matter

- **Without keys**: deleting 1 item from a 100-item list triggers 99 recompositions because Compose cannot match old items to new items by position.
- **With keys**: only 1 recomposition occurs -- Compose knows exactly which item was removed.

Keys also preserve component state (e.g., text field content, scroll position within an item) across reorderings.

```kotlin
// WRONG -- no keys, poor performance and lost state
LazyColumn {
    items(tasks) { task ->
        TaskRow(task)
    }
}

// CORRECT -- stable unique keys
LazyColumn {
    items(
        items = tasks,
        key = { task -> task.id },  // Unique, stable identifier
    ) { task ->
        TaskRow(task)
    }
}
```

---

## 4. contentType for Composition Reuse

`contentType` tells Compose which items share the same visual structure, enabling it to reuse compositions between items of the same type -- similar to `RecyclerView` view types.

Without `contentType`, Compose may try to reuse a Header composition slot for a ListItem, causing unnecessary recomposition overhead.

```kotlin
LazyColumn {
    item(contentType = "header") {
        SectionHeader("Recent")
    }

    items(
        items = recentMessages,
        key = { it.id },
        contentType = { "message" },
    ) { message ->
        MessageRow(message)
    }

    item(contentType = "header") {
        SectionHeader("Older")
    }

    items(
        items = olderMessages,
        key = { it.id },
        contentType = { "message" },
    ) { message ->
        MessageRow(message)
    }
}
```

---

## 5. Modifier.animateItem()

Animate item placement changes (reordering, insertion, removal). Requires `key` to be set so Compose can track items across data changes.

> Note: `Modifier.animateItemPlacement()` is deprecated. Use `Modifier.animateItem()` instead, which supports appear / disappear / placement animations together. The new signature accepts three optional parameters: `fadeInSpec`, `placementSpec`, and `fadeOutSpec`.

```kotlin
@Composable
fun AnimatedTaskList(tasks: List<Task>) {
    LazyColumn {
        items(
            items = tasks,
            key = { it.id },
        ) { task ->
            TaskRow(
                task = task,
                modifier = Modifier.animateItem(
                    // Customize animation specs if needed
                    fadeInSpec = tween(durationMillis = 250),
                    fadeOutSpec = tween(durationMillis = 250),
                    placementSpec = spring(
                        dampingRatio = Spring.DampingRatioMediumBouncy,
                        stiffness = Spring.StiffnessLow,
                    ),
                ),
            )
        }
    }
}
```

---

## 6. Sticky Headers

`stickyHeader` pins a header at the top of the list until the next sticky header pushes it away.

```kotlin
@Composable
fun ContactList(groupedContacts: Map<Char, List<Contact>>) {
    LazyColumn {
        groupedContacts.forEach { (letter, contacts) ->
            stickyHeader(key = "header_$letter") {
                Text(
                    text = letter.toString(),
                    modifier = Modifier
                        .fillMaxWidth()
                        .background(MaterialTheme.colorScheme.surfaceVariant)
                        .padding(horizontal = 16.dp, vertical = 8.dp),
                    style = MaterialTheme.typography.titleMedium,
                )
            }

            items(
                items = contacts,
                key = { it.id },
            ) { contact ->
                ContactRow(contact)
            }
        }
    }
}
```

---

## 7. Content Padding and Spacing

### contentPadding

Adds padding around the entire list content without clipping items during scroll. Items scroll behind the padding area, unlike `Modifier.padding()` which would clip.

### Arrangement.spacedBy()

Use arrangement spacing instead of adding manual padding/spacer items.

```kotlin
@Composable
fun SpacedList(items: List<Item>) {
    LazyColumn(
        // Padding around the entire scrollable content
        contentPadding = PaddingValues(
            horizontal = 16.dp,
            vertical = 8.dp,
        ),
        // Uniform spacing between items -- no manual Spacer needed
        verticalArrangement = Arrangement.spacedBy(12.dp),
    ) {
        items(
            items = items,
            key = { it.id },
        ) { item ->
            ItemCard(item)
        }
    }
}

// For grids, use both arrangements
LazyVerticalGrid(
    columns = GridCells.Fixed(2),
    contentPadding = PaddingValues(16.dp),
    horizontalArrangement = Arrangement.spacedBy(8.dp),
    verticalArrangement = Arrangement.spacedBy(8.dp),
) {
    // ...
}
```

---

## 8. Scroll State Control

`rememberLazyListState()` gives programmatic access to scroll position and enables scroll-dependent UI logic.

```kotlin
@Composable
fun ScrollableListWithFab(messages: List<Message>) {
    val listState = rememberLazyListState()
    val coroutineScope = rememberCoroutineScope()

    // Derive whether the scroll-to-top button should show.
    // derivedStateOf avoids recomposition on every pixel of scroll.
    val showScrollToTop by remember {
        derivedStateOf { listState.firstVisibleItemIndex > 5 }
    }

    Box {
        LazyColumn(state = listState) {
            items(
                items = messages,
                key = { it.id },
            ) { message ->
                MessageRow(message)
            }
        }

        AnimatedVisibility(
            visible = showScrollToTop,
            modifier = Modifier
                .align(Alignment.BottomEnd)
                .padding(16.dp),
        ) {
            FloatingActionButton(
                onClick = {
                    coroutineScope.launch {
                        // animateScrollToItem for smooth scroll
                        listState.animateScrollToItem(index = 0)
                        // scrollToItem for instant jump
                        // listState.scrollToItem(index = 0)
                    }
                },
            ) {
                Icon(Icons.Default.KeyboardArrowUp, contentDescription = "Scroll to top")
            }
        }
    }
}
```

---

## 9. Paging 3 Integration

The Paging Compose library bridges `PagingData` from Paging 3 into lazy lists.

Dependency: `androidx.paging:paging-compose:<version>`

```kotlin
@Composable
fun PagedArticleList(viewModel: ArticleViewModel = hiltViewModel()) {
    val articles = viewModel.articlePager.collectAsLazyPagingItems()

    LazyColumn {
        items(
            count = articles.itemCount,
            key = articles.itemKey { it.id },
            contentType = articles.itemContentType { "article" },
        ) { index ->
            val article = articles[index]
            if (article != null) {
                ArticleRow(article)
            }
        }

        // Handle load states
        when (articles.loadState.append) {
            is LoadState.Loading -> {
                item { CircularProgressIndicator(Modifier.fillMaxWidth().padding(16.dp)) }
            }
            is LoadState.Error -> {
                item {
                    RetryButton(onClick = { articles.retry() })
                }
            }
            else -> {}
        }
    }
}
```

---

## 10. Scroll Indicators (Compose Foundation 1.11, January 2026)

`Modifier.scrollIndicator(state)` and `rememberScrollIndicatorState()` provide a stock scroll indicator (scrollbar) for `LazyColumn`/`LazyRow`/scrollable containers without writing custom drawing code:

```kotlin
val listState = rememberLazyListState()
val indicatorState = rememberScrollIndicatorState(listState)
LazyColumn(
    state = listState,
    modifier = Modifier.scrollIndicator(indicatorState)
) { /* items */ }
```

---

## 11. Performance Rules

1. **Never nest same-direction scrollables.** A `LazyColumn` inside a `Column(Modifier.verticalScroll())` will crash or produce undefined behavior. Use nested `LazyColumn` items directly in the outer `LazyColumn` DSL instead.

2. **Avoid 0-pixel-sized items.** Items with no intrinsic size (e.g., an image that has not loaded yet) get composed but may cause layout thrashing. Provide a placeholder size with `Modifier.size()` or `Modifier.defaultMinSize()`.

3. **Minimize composable elements per `item {}` block.** Each `item {}` emits a single composition unit. Deeply nested composable trees inside a single item increase composition and measurement cost. Extract heavy sub-trees into separate composables and consider breaking large items into multiple list items.

4. **Always benchmark in release mode with R8.** Debug builds are 5-10x slower for Compose. Use `benchmarkRule` with Macrobenchmark or manual profiling in a release build to get accurate performance measurements.

5. **Use `key` and `contentType` on every list.** These are not optional optimizations -- they are required for correct and performant lists. See sections 3 and 4 above.

6. **Defer reads with `derivedStateOf`.** When reacting to scroll position, wrap state reads in `derivedStateOf` to avoid recomposing on every frame. See section 8 above.

7. **Prefer `items(list)` over `items(list.size) { list[it] }`.** The collection overload enables internal optimizations and is less error-prone.

---

## 12. Prefetch / Cache Window and Nested Lazy Lists (BOM 2025.12+)

Recent versions of Compose Foundation introduce **`LazyLayoutCacheWindow`**, which lets you explicitly declare how much off-screen content (in pixels or viewport multiples) is retained or prefetched ahead of and behind the visible region. This controls how much off-screen content is composed in advance, smoothing out dropped frames during fast scrolling and overscroll bounces. A window that is too large wastes memory; one that is too small loses the prefetch benefit. Tune it based on typical item height and scroll velocity.

```kotlin
// The exact API shape follows the official documentation; this is a minimal illustration:
// Configure the cache window on LazyListState to control off-screen prefetch range.
val listState = rememberLazyListState(
    cacheWindow = LazyLayoutCacheWindow(/* pass ahead / behind pixels per the official signature */),
)
LazyColumn(state = listState) { /* items */ }
```

See: https://developer.android.com/develop/ui/compose/lists

More importantly, starting with BOM **2025.12**, **nested lazy list prefetch** (for example, a `LazyRow` embedded inside a `LazyColumn`) enables **pausable composition** by default: the prefetch work for the inner row can be sliced and executed during idle frames on the main thread, so horizontal card streams no longer drop frames when the outer list scrolls quickly. Overall scroll performance is now on par with RecyclerView. No opt-in code changes are required -- a BOM upgrade is sufficient -- but be aware that this changes the timing of side effects fired inside list items (see the "Side-effect pitfalls in lazy lists" section in `references/side-effects.md`).
