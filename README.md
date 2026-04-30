# android-compose-skill

> **Language** — English · [中文](README.zh-CN.md)

A Claude Code skill that delivers standards, best practices, and official API guidance for Jetpack Compose development.

> **Current version** — Compose BOM **2026.04.01**

## Features

- **Progressive loading architecture** — `SKILL.md` contains only core principles and a routing table; `references/` are loaded on demand and won't blow up the context window
- **17 in-depth references** — Covering the full Compose development surface, from API design to accessibility, from state management to performance
- **Always up to date** — Built around Kotlin 2.0.20+ / Compose BOM 2026.04.01+ / Strong Skipping

## Triggers

This skill activates automatically in Claude Code when you:

- Create or review Compose UI components
- Work on Compose state management, state hoisting, or recomposition optimization
- Implement animations, gestures, or custom layouts
- Build lists with LazyColumn / LazyGrid
- Handle side effects (LaunchedEffect, DisposableEffect, etc.)
- Design Modifier chains or custom Modifiers
- Configure Material 3 theming and dynamic color
- Implement accessibility semantics
- Write Compose UI tests
- Migrate from XML Views to Compose

## Reference Docs

| Category                   | File                                                      | Topics                                                                                                                                |
|----------------------------|-----------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------|
| **API design & architecture** | [`api-guidelines.md`](references/api-guidelines.md)       | Naming conventions, parameter ordering, Slot APIs, emit vs return rules                                                               |
|                            | [`composition-local.md`](references/composition-local.md) | CompositionLocal use cases, types, alternatives, anti-patterns (prefer `compositionLocalWithHostDefaultOf` in KMP / multiplatform)    |
|                            | [`modifiers.md`](references/modifiers.md)                 | Modifier conventions, ordering, custom Modifiers, migration to Modifier.Node                                                          |
| **State & side effects**   | [`state-management.md`](references/state-management.md)   | State hoisting, remember vs rememberSaveable vs retain(), ViewModel, collectAsStateWithLifecycle                                      |
|                            | [`side-effects.md`](references/side-effects.md)           | LaunchedEffect, DisposableEffect, SideEffect, produceState, derivedStateOf, snapshotFlow                                              |
| **Performance & stability** | [`performance.md`](references/performance.md)             | Recomposition control, deferred reads, lambda Modifiers, Backwards Writes, Pausable Composition                                       |
|                            | [`stability.md`](references/stability.md)                 | Strong Skipping, @Stable/@Immutable, stability configuration, compiler reports, opt-out annotations                                   |
| **UI components & layout** | [`lists-and-grids.md`](references/lists-and-grids.md)     | LazyColumn/Row/Grid, keys, contentType, animateItem, Paging 3, nested scrolling                                                       |
|                            | [`theming.md`](references/theming.md)                     | Material 3 theming, dynamic color, custom design systems, Material Expressive                                                         |
|                            | [`text-and-input.md`](references/text-and-input.md)       | Modern text input based on `TextFieldState`, `SecureTextField`, AutoSize, Autofill, rich text                                         |
|                            | [`animations.md`](references/animations.md)               | AnimatedVisibility, AnimatedContent, shared elements, animate*AsState, transitions                                                    |
|                            | [`adaptive-layouts.md`](references/adaptive-layouts.md)   | WindowSizeClass, canonical layouts, List-Detail, Supporting Pane, foldables                                                           |
| **Quality & migration**    | [`accessibility.md`](references/accessibility.md)         | Semantics, traversal order, touch targets, merge/clear semantics, UI Check                                                            |
|                            | [`testing.md`](references/testing.md)                     | ComposeTestRule, semantics queries, synchronization, common testing patterns                                                          |
|                            | [`interop.md`](references/interop.md)                     | AndroidView, ComposeView, RecyclerView migration, two-way interop                                                                     |
|                            | [`navigation.md`](references/navigation.md)               | Navigation 3: NavKey, NavDisplay, deep links, multiple back stacks, adaptive scenes                                                   |
|                            | [`tooling.md`](references/tooling.md)                     | Preview wrappers (`@PreviewWrapper` / `PreviewWrapperProvider`), trackpad / Pan / Scale input event changes, KMP-friendly `compositionLocalWithHostDefaultOf` |

## Installation

**macOS / Linux**

```bash
git clone https://github.com/zqcformix/android-compose-skill.git ~/.claude/skills/android-compose-skill
cd ~/.claude/skills/android-compose-skill
rm -rf .git .github .claude README.md README.zh-CN.md
```

**Windows (PowerShell / pwsh)**

```powershell
git clone https://github.com/zqcformix/android-compose-skill.git "$env:USERPROFILE\.claude\skills\android-compose-skill"
cd "$env:USERPROFILE\.claude\skills\android-compose-skill"
Remove-Item -Recurse -Force .git, .github, .claude, README.md, README.zh-CN.md
```

## License

MIT
