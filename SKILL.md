---
name: android-compose-skill
description: >
  Jetpack Compose development standards, best practices, and official API guidelines for Android,
  baselined on Compose BOM 2026.04.01+ / Compose 1.11 / Material 3 1.4 stable + 1.5 alpha18 /
  Navigation 3 1.1 / Kotlin 2.0.20+.
  Trigger when: (1) Creating or reviewing Compose UI components or screens,
  (2) Working with Compose state management, state hoisting, or recomposition optimization,
  (3) Implementing Compose animations (AnimatedContent, AnimatedVisibility, shared element transitions
  including cross-Scene shared elements in Navigation 3),
  (4) Building Compose lists (LazyColumn/LazyRow/LazyGrid) with performance concerns,
  including the off-screen LaunchedEffect pitfall and Modifier.onVisibilityChanged,
  (5) Using Compose side-effects (LaunchedEffect, SideEffect, DisposableEffect, RetainedEffect/retain()),
  (6) Working with Compose Modifiers, custom Canvas drawing, or custom Modifier.Node /
  MeasuredSizeAwareModifierNode implementations,
  (7) Building text input with TextFieldState, BasicTextField, or SecureTextField,
  (8) Using Jetpack Navigation 3 (NavDisplay, SceneStrategy lists, ResultEventBus, deep links,
  multiple back stacks, dialogs/bottom sheets/list-detail/two-pane scenes),
  (9) Theming with Material 3 1.4/1.5 including Material Expressive and NavigationSuiteScaffold,
  (10) Adaptive layouts using WindowSizeClass and NavigationSuiteScaffold,
  (11) Authoring previews with @PreviewWrapper / PreviewWrapperProvider, or handling trackpad / Pan /
  Scale pointer event changes,
  (12) Sharing Compose code via KMP using compositionLocalWithHostDefaultOf,
  (13) Writing Compose UI tests against the v2 Compose UI Test API (StandardTestDispatcher default),
  (14) Preserving state across configuration changes or navigation with retain() / RetainedEffect (experimental),
  (15) Tuning performance via Strong Skipping (Kotlin 2.0.20+), Pausable Composition, and the LinkBuffer SlotTable,
  (16) Making Compose UI accessible,
  (17) Migrating from XML Views to Compose or interop between Views and Compose.
  Always trigger for any Compose-related code review, UI implementation, or architecture question.
  Even if the user doesn't explicitly mention "Compose", trigger when working on Kotlin Android UI code
  that uses @Composable functions, Modifier chains, or state management patterns.
---

# Jetpack Compose — Best Practices & Guidelines

**Target:** Kotlin 2.0.20+ / Compose BOM 2026.04.01+ (recommended baseline) / Strong Skipping enabled by default / Pausable Composition enabled by default / Navigation 3 1.0 stable / Material 3 1.4.0 stable / SharedTransitionLayout stable.

## Core Principles

1. **Declarative & Unidirectional** — State flows down, events flow up. Never mutate shared state during composition.
2. **Composable functions are cheap** — They may re-execute at any time, in any order, or in parallel. Keep them fast, idempotent, and side-effect free.
3. **Measured over inferred** — Use compiler reports and Layout Inspector to verify stability and skip rates, not assumptions.
4. **Narrow scope** — Pass the minimum data each composable needs. Prefer individual parameters over whole objects.
5. **Stateless by default** — Hoist state out of composables; keep stateful wrappers thin.

## Reference Routing

Read **only** the reference file(s) relevant to the current task. Do not load all references.

### API Design & Architecture

| Scenario | Reference |
|----------|-----------|
| Naming conventions, parameter ordering, Slot API, emit vs return rule | `references/api-guidelines.md` |
| CompositionLocal: when to use, types, alternatives, anti-patterns (for KMP / multiplatform environments prefer `compositionLocalWithHostDefaultOf`, import: `androidx.compose.runtime.compositionLocalWithHostDefaultOf`) | `references/composition-local.md` |
| Modifier conventions, ordering, custom modifiers, Modifier.Node migration | `references/modifiers.md` |

### State & Effects

| Scenario | Reference |
|----------|-----------|
| State hoisting, remember vs rememberSaveable vs retain(), ViewModel, collectAsStateWithLifecycle | `references/state-management.md` |
| LaunchedEffect, DisposableEffect, SideEffect, produceState, derivedStateOf, snapshotFlow | `references/side-effects.md` |

### Performance & Stability

| Scenario | Reference |
|----------|-----------|
| Recomposition control, deferred reads, lambda modifiers, backwards writes, Pausable Composition | `references/performance.md` |
| Strong Skipping, @Stable/@Immutable, stability config, compiler reports, opt-out annotations | `references/stability.md` |

### UI Components & Layout

| Scenario | Reference |
|----------|-----------|
| LazyColumn/Row/Grid: keys, contentType, animateItem, Paging 3, nested scroll | `references/lists-and-grids.md` |
| Material 3 theming, dynamic color, custom design systems, Material Expressive | `references/theming.md` |
| Modern text input based on `TextFieldState`, `SecureTextField`, AutoSize, Autofill, rich text | `references/text-and-input.md` |
| AnimatedVisibility, AnimatedContent, shared elements, animate*AsState, transitions | `references/animations.md` |
| WindowSizeClass, canonical layouts, list-detail, supporting pane, foldables | `references/adaptive-layouts.md` |

### Quality & Migration

| Scenario | Reference |
|----------|-----------|
| Semantics, traversal order, touch targets, merge/clear semantics, UI Check | `references/accessibility.md` |
| ComposeTestRule, semantics queries, synchronization, common test patterns | `references/testing.md` |
| AndroidView, ComposeView, RecyclerView migration, bidirectional interop | `references/interop.md` |
| Navigation 3: NavKey, NavDisplay, deep links, multiple backstacks, adaptive scenes | `references/navigation.md` |
| Preview wrapper (`@PreviewWrapper` / `PreviewWrapperProvider`), trackpad / Pan / Scale input event changes, KMP-friendly `compositionLocalWithHostDefaultOf` | `references/tooling.md` |
