# android-compose-skill

> **语言** — [English](README.md) · 中文

Claude Code skill，为 Jetpack Compose 开发提供标准规范、最佳实践与官方 API 指南。

> **当前版本** — Compose BOM **2026.04.01**

## 特性

- **渐进加载架构** — `SKILL.md` 仅含核心原则与路由表，`references/` 按需加载，不会占满上下文窗口
- **17 篇深度参考** — 覆盖 Compose 开发全链路，从 API 设计到无障碍、从状态管理到性能优化
- **始终保持最新** — 基于 Kotlin 2.0.20+ / Compose BOM 2026.04.01+ / Strong Skipping

## 触发条件

当你在 Claude Code 中执行以下操作时，此 skill 会自动激活：

- 创建或审查 Compose UI 组件
- 处理 Compose 状态管理、状态提升、重组优化
- 编写动画、手势或自定义布局
- 使用 LazyColumn/LazyGrid 等列表组件
- 处理副作用（LaunchedEffect、DisposableEffect 等）
- 设计 Modifier 链或自定义 Modifier
- 配置 Material 3 主题与动态配色
- 实现无障碍语义
- 编写 Compose UI 测试
- 从 XML Views 迁移到 Compose

## 参考文档

| 分类            | 文件                                                        | 主题                                                                                              |
|---------------|-----------------------------------------------------------|-------------------------------------------------------------------------------------------------|
| **API 设计与架构** | [`api-guidelines.md`](references/api-guidelines.md)       | 命名规范、参数排序、Slot API、emit vs return 规则                                                            |
|               | [`composition-local.md`](references/composition-local.md) | CompositionLocal 使用场景、类型、替代方案、反模式（KMP / 多平台环境优先使用 `compositionLocalWithHostDefaultOf`）           |
|               | [`modifiers.md`](references/modifiers.md)                 | Modifier 约定、排序、自定义 Modifier、Modifier.Node 迁移                                                    |
| **状态与副作用**    | [`state-management.md`](references/state-management.md)   | 状态提升、remember vs rememberSaveable vs retain()、ViewModel、collectAsStateWithLifecycle              |
|               | [`side-effects.md`](references/side-effects.md)           | LaunchedEffect、DisposableEffect、SideEffect、produceState、derivedStateOf、snapshotFlow             |
| **性能与稳定性**    | [`performance.md`](references/performance.md)             | 重组控制、延迟读取、lambda Modifier、Backwards Writes、Pausable Composition                                |
|               | [`stability.md`](references/stability.md)                 | Strong Skipping、@Stable/@Immutable、稳定性配置、编译器报告、opt-out 注解                                       |
| **UI 组件与布局**  | [`lists-and-grids.md`](references/lists-and-grids.md)     | LazyColumn/Row/Grid、keys、contentType、animateItem、Paging 3、嵌套滚动                                  |
|               | [`theming.md`](references/theming.md)                     | Material 3 主题、动态配色、自定义设计系统、Material Expressive                                                  |
|               | [`text-and-input.md`](references/text-and-input.md)       | 基于 `TextFieldState` 的现代文本输入、`SecureTextField`、AutoSize、Autofill、富文本                             |
|               | [`animations.md`](references/animations.md)               | AnimatedVisibility、AnimatedContent、共享元素、animate*AsState、transitions                             |
|               | [`adaptive-layouts.md`](references/adaptive-layouts.md)   | WindowSizeClass、典型布局、List-Detail、Supporting Pane、折叠屏                                            |
| **质量与迁移**     | [`accessibility.md`](references/accessibility.md)         | 语义、遍历顺序、触摸目标、merge/clear 语义、UI Check                                                            |
|               | [`testing.md`](references/testing.md)                     | ComposeTestRule、语义查询、同步、常见测试模式                                                                  |
|               | [`interop.md`](references/interop.md)                     | AndroidView、ComposeView、RecyclerView 迁移、双向互操作                                                    |
|               | [`navigation.md`](references/navigation.md)               | Navigation 3：NavKey、NavDisplay、深链、多 backstack、自适应 scenes                                        |
|               | [`tooling.md`](references/tooling.md)                     | Preview wrapper（`@PreviewWrapper` / `PreviewWrapperProvider`）、trackpad / Pan / Scale 输入事件变更、KMP 友好的 `compositionLocalWithHostDefaultOf` |

## 安装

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

## 许可证

MIT
