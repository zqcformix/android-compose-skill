---
source_url: https://developer.android.com/blog/posts/whats-new-in-the-jetpack-compose-april-26-release
volatility: medium
last_reviewed: 2026-04-30
compose_bom_verified: "2026.04.01"
---
# Tooling

> Reference for Compose tooling and platform input behavior. This document covers: Android Studio Preview enhancements (`@PreviewWrapper` / `PreviewWrapperProvider`), input device event changes (trackpad `PointerType` / `Pan` / `Scale` split), and the KMP / Multiplatform-friendly `compositionLocalWithHostDefaultOf`.

References:
- April '26 Release Notes: https://developer.android.com/blog/posts/whats-new-in-the-jetpack-compose-april-26-release
- Compose UI release notes: https://developer.android.com/jetpack/androidx/releases/compose-ui
- Compose Runtime release notes: https://developer.android.com/jetpack/androidx/releases/compose-runtime

---

## 1. Preview Wrappers (`@PreviewWrapper` / `PreviewWrapperProvider`)

Android Studio Preview 1.11+ introduces **custom previews**: by implementing the `PreviewWrapperProvider` interface and adding `@PreviewWrapper(...)` to a `@Preview` / `@MultiPreview` function, you can inject a theme, `CompositionLocal`, fake state, or any other "wrapper" uniformly across an entire group of previews, instead of writing `MyTheme { ... }` inside every preview.

This applies only to Android Studio Preview rendering and does not appear on the runtime call stack.

### 1.1 Interface and annotation

Actual definition (from `androidx.compose.ui.tooling.preview` source):

```kotlin
package androidx.compose.ui.tooling.preview

import androidx.compose.runtime.Composable
import kotlin.reflect.KClass

interface PreviewWrapperProvider {
    @Composable fun Wrap(content: @Composable () -> Unit)
}

@MustBeDocumented
@Retention(AnnotationRetention.BINARY)
@Target(AnnotationTarget.FUNCTION)
annotation class PreviewWrapper(val wrapper: KClass<out PreviewWrapperProvider>)
```

Key points:

- The **interface** is `PreviewWrapperProvider`, containing `@Composable fun Wrap(content: @Composable () -> Unit)`.
- The **annotation** is `@PreviewWrapper(val wrapper: KClass<out PreviewWrapperProvider>)`.
- The annotation can only be applied to functions (`@Target(AnnotationTarget.FUNCTION)`).
- **Not repeatable** — each preview uses only one wrapper; if you need multiple wrappers, combine them into a single composite wrapper class.
- The wrapper class must have a no-argument default constructor.
- The annotation on a function applies to **all** `@Preview`s on that function, including previews expanded indirectly via `@MultiPreview`.

Usage example:

```kotlin
class MyAppPreviewWrapper : PreviewWrapperProvider {
    @Composable
    override fun Wrap(content: @Composable () -> Unit) {
        MyAppTheme { content() }
    }
}

@PreviewWrapper(MyAppPreviewWrapper::class)
@Preview
@Composable
fun MyScreenPreview() {
    MyScreen()
}
```

### 1.2 When to use

- Reuse the same theme or `CompositionLocalProvider` wrapping across multiple `@Preview`s.
- Inject fake `LocalNavController` / `LocalAnalytics` / `LocalSnackbarHostState` etc. into previews, without writing a provider in every preview.
- Combine with `@MultiPreview` (multi-device / multi-theme) to apply the wrapping in one shot.

### 1.3 When not to use

- Different previews need different wrappers (e.g. separate light / dark wrappers): keeping each preview's explicit `MyTheme { ... }` is clearer.
- The wrapper needs parameterization / dynamic state: `PreviewWrapperProvider.Wrap` only receives `content`, not external arguments; keep dynamic parts inside the previewed function body.

### 1.4 Relationship to existing Preview annotations

| Scenario | Recommended approach |
|------|---------|
| Single preview, single theme | Use `MyTheme { ... }` directly inside the preview function |
| Many previews in the same file / module sharing a theme | Define `ThemeWrapper : PreviewWrapperProvider` + `@PreviewWrapper(ThemeWrapper::class)` |
| Multi-device / multi-theme matrix | Custom `@MultiPreview` annotation + `@PreviewWrapper(...)` combination |
| Inject fake `CompositionLocal` values | Provide them inside `Wrap { content -> CompositionLocalProvider(...) { content() } }` |

Reference:
- April '26 release blog: https://developer.android.com/blog/posts/whats-new-in-the-jetpack-compose-april-26-release
- Official Preview documentation: https://developer.android.com/develop/ui/compose/tooling/previews

---

## 2. Input event changes (Compose 1.11)

Compose 1.11 aligns trackpad handling with the platform's advanced trackpad gesture recognition introduced in API 34, exposing it as new `PointerEventType` values. This brings two **breaking behavior changes** that you should audit existing pointer-input code for during the upgrade.

### 2.1 Trackpad `PointerType` behavior change

**Change:** Basic trackpad events change from `PointerType.Touch` to `PointerType.Mouse`.

Actual `PointerType` definition (from `androidx.compose.ui.input.pointer.PointerType` source):

```kotlin
package androidx.compose.ui.input.pointer

@JvmInline
value class PointerType private constructor(private val value: Int) {
    companion object {
        val Unknown = PointerType(0)
        val Touch = PointerType(1)
        val Mouse = PointerType(2)
        val Stylus = PointerType(3)
        val Eraser = PointerType(4)
    }
}
```

> Quoting the official release blog: "Basic trackpad events will now generally be considered `PointerType.Mouse` events, aligning mouse and trackpad behavior to better match user expectations. Previously, these trackpad events were interpreted as fake touchscreen fingers of `PointerType.Touch`."

Direct benefits:

- In components such as `Modifier.scrollable` / `Modifier.transformable`, trackpad drags are no longer misinterpreted as touch scrolling (previously "click + drag" would trigger scrolling instead of selection).
- `Modifier.scrollable` / `Modifier.transformable` now automatically recognize two-finger swipe / pinch gestures reported by API 34+ platforms, with no custom code required.

Migration checklist (**breaking**):

- Any code in `awaitPointerEvent` / `pointerInput` that branches on `PointerType`: the assumption "trackpad == Touch" no longer holds.
- Custom touch vs mouse routing: trackpad now goes through the mouse branch; verify that the mouse branch correctly handles it (typical cases include hover, scroll wheel, right-click).
- Custom scroll / zoom gesture recognizers: legacy implementations that relied on "fake Touch events" may no longer be triggered. Switch to `Modifier.scrollable` / `Modifier.transformable` or the Pan / Scale sub-events below.

```kotlin
// Before (old assumption: trackpad goes through the Touch branch)
Modifier.pointerInput(Unit) {
    awaitPointerEventScope {
        while (true) {
            val event = awaitPointerEvent()
            val type = event.changes.firstOrNull()?.type
            when (type) {
                PointerType.Touch -> handleTouchOrTrackpad(event)
                PointerType.Mouse -> handleMouseOnly(event)
                else -> Unit
            }
        }
    }
}

// After (trackpad now shares the Mouse branch)
Modifier.pointerInput(Unit) {
    awaitPointerEventScope {
        while (true) {
            val event = awaitPointerEvent()
            val type = event.changes.firstOrNull()?.type
            when (type) {
                PointerType.Touch -> handleTouchOnly(event)
                PointerType.Mouse -> handleMouseOrTrackpad(event)
                else -> Unit
            }
        }
    }
}
```

### 2.2 `PointerEventType.Pan` / `Scale` split (**breaking**)

To let pointer-input handlers accurately distinguish "gesture start / in-progress / end", the previously single `PointerEventType.Pan` and `PointerEventType.Scale` have each been split into three phases.

Actual `PointerEventType` definition (from `androidx.compose.ui.input.pointer.PointerEventType` source):

```kotlin
package androidx.compose.ui.input.pointer

@JvmInline
value class PointerEventType private constructor(internal val value: Int) {
    companion object {
        val Unknown = PointerEventType(0)
        val Press = PointerEventType(1)
        val Release = PointerEventType(2)
        val Move = PointerEventType(3)
        val Enter = PointerEventType(4)
        val Exit = PointerEventType(5)
        val Scroll = PointerEventType(6)
        val ScaleStart = PointerEventType(7)
        val ScaleChange = PointerEventType(8)
        val ScaleEnd = PointerEventType(9)
        val PanStart = PointerEventType(10)
        val PanMove = PointerEventType(11)
        val PanEnd = PointerEventType(12)
    }
}
```

Old vs new mapping:

| Old (no longer available / no longer fired) | New (1.11) |
|---|---|
| `PointerEventType.Pan` | `PointerEventType.PanStart` / `PanMove` / `PanEnd` |
| `PointerEventType.Scale` | `PointerEventType.ScaleStart` / `ScaleChange` / `ScaleEnd` |

> **Naming difference (easy to get wrong)**: The middle phase of Scale is **`ScaleChange`** (not `ScaleMove`), and the middle phase of Pan is **`PanMove`** (not `PanChange`). The two groups intentionally use different verbs — double-check before writing the `when` branches.

Two new fields are also added on `PointerInputChange` to read the per-event delta:

- `scaleFactor: Float` — the scale factor of this event relative to the previous one, defaults to `1f`.
- `panOffset: Offset` — the position delta of this event relative to the previous one, defaults to `Offset.Zero`.

Migration example:

```kotlin
// Before
Modifier.pointerInput(Unit) {
    awaitPointerEventScope {
        while (true) {
            val event = awaitPointerEvent()
            when (event.type) {
                PointerEventType.Pan -> applyPan(event)
                PointerEventType.Scale -> applyScale(event)
            }
        }
    }
}

// After — split into Start / Move(Change) / End phases
Modifier.pointerInput(Unit) {
    awaitPointerEventScope {
        while (true) {
            val event = awaitPointerEvent()
            when (event.type) {
                PointerEventType.PanStart -> beginPan()
                PointerEventType.PanMove  -> applyPan(event) // event.changes.first().panOffset
                PointerEventType.PanEnd   -> endPan()

                PointerEventType.ScaleStart  -> beginScale()
                PointerEventType.ScaleChange -> applyScale(event) // event.changes.first().scaleFactor
                PointerEventType.ScaleEnd    -> endScale()
            }
        }
    }
}
```

Practical impact: with the split, you can observe the boundary events for "the user just lifted their fingers / just started pinching", which lets you correctly trigger animation snap-back, fling inertia, undo-stack snapshots, and other finalization logic — under the old single-event model these had to be estimated via timeout heuristics.

### 2.3 Simulating trackpad input in tests

Currently (BOM 2026.04.01 / Compose UI Test 1.11.0) a public `performTrackpadInput` API on `androidx.compose.ui.test.SemanticsNodeInteraction` has not been confirmed — the method cannot be located in Android Studio's decompiled sources at this time.

If trackpad events need to be simulated precisely in tests, you can use `performMouseInput { ... }` for now together with manually dispatched `PointerEventType.PanStart` / `PanMove` / `PanEnd`, `ScaleStart` / `ScaleChange` / `ScaleEnd`, etc.; this covers most scenarios after "trackpad is now classified as Mouse". This section will be updated if a dedicated API is added in subsequent release notes.

The confirmed input testing APIs still include `performTouchInput { }` (touchscreen), `performMouseInput { }` (mouse / trackpad), and `performKeyInput { }` (keyboard); pick whichever fits.

(Reference Compose UI Test release notes: https://developer.android.com/jetpack/androidx/releases/compose-ui )

---

## 3. KMP / Multiplatform-friendly CompositionLocal

### 3.1 `compositionLocalWithHostDefaultOf`

Defined in compose-runtime (does not depend on compose-ui):

```kotlin
import androidx.compose.runtime.compositionLocalWithHostDefaultOf
```

Actual signature (from source):

```kotlin
public fun <T> compositionLocalWithHostDefaultOf(
    key: HostDefaultKey<T>
): ProvidableCompositionLocal<T> = compositionLocalWithComputedDefaultOf {
    LocalHostDefaultProvider.currentValue.getHostDefault(key)
}
```

Key points:

- Function signature: `fun <T> compositionLocalWithHostDefaultOf(key: HostDefaultKey<T>): ProvidableCompositionLocal<T>`.
- Parameter `key: HostDefaultKey<T>` — a platform-specific opaque key (typically a Resource ID on Android).
- Returns `ProvidableCompositionLocal<T>` — overridable via `provides` like a regular CompositionLocal.
- Default value resolution: queries the current **`LocalHostDefaultProvider`** in the composition for `HostDefaultProvider.getHostDefault(key)`.
- If the host cannot find the key, `getHostDefault(key)` returns `null`; when `T` is a non-nullable type, accessing `.current` will throw `NullPointerException`.
- Decoupling: the CompositionLocal definition does not need to depend directly on a specific platform (such as the Android View system); the host provides the default value at runtime.

Related APIs:

- `HostDefaultKey<T>` — `androidx.compose.runtime.HostDefaultKey` (the key type, typically expressed as a Resource ID on Android).
- `LocalHostDefaultProvider` — a CompositionLocal supplied at runtime by the host with its current `HostDefaultProvider` instance.
- `HostDefaultProvider` — exposes the `getHostDefault(key)` interface, implemented by the host to return platform-specific default values.

**Use case:** Create a `CompositionLocal` in KMP `commonMain` or any library module that cannot (and should not) depend on `compose-ui`, deferring the "host default value" to be supplied at runtime by the host. On Android the host default is taken from the View tree (e.g. `ViewTreeHostDefaultKey`); on Desktop / iOS / Web and other hosts each registers its own.

> Quoting the official release blog: "We introduced `HostDefaultProvider`, `LocalHostDefaultProvider`, `HostDefaultKey`, and `ViewTreeHostDefaultKey` to supply host-level services directly through compose-runtime. This removes the need for libraries to depend on `compose-ui` for lookups, better supporting Kotlin Multiplatform."

Minimal usage form:

```kotlin
// 1. Declare in KMP commonMain or any module that does not depend on compose-ui
private val LocalAppDimensKey: HostDefaultKey<AppDimens> = /* host-specific key */
val LocalAppDimens: ProvidableCompositionLocal<AppDimens> =
    compositionLocalWithHostDefaultOf(LocalAppDimensKey)

// 2. The host (e.g. an Android Activity) supplies a HostDefaultProvider via LocalHostDefaultProvider.
//    It implements getHostDefault(key) to return platform-specific default values.
//    (On Android, a common practice is to read from the View tree / Resources.)

// 3. Consumer side (commonMain): read via .current as usual
@Composable
fun UseDimens() {
    val dimens = LocalAppDimens.current // If the host has not registered the key and T is non-nullable, this throws NPE
    // ...
}
```

Note: if the host has not registered any default value for `LocalAppDimensKey`, `getHostDefault(key)` returns `null`; when `T` is a non-nullable type (such as `AppDimens` above), reading `.current` will throw `NullPointerException`. Production code should either declare `T` as nullable (`AppDimens?`) and explicitly handle null, or ensure that the host has registered the key in tests / integration.

### 3.2 Differences from `compositionLocalOf` / `staticCompositionLocalOf`

| Factory | Default value source | Read tracking | Typical use |
|------|----------|---------|---------|
| `compositionLocalOf { ... }` | Computable in compose-runtime | Fine-grained, only the composables that read it are invalidated | App-level mutable values (spacing, accent color) |
| `staticCompositionLocalOf { ... }` | Same as above | No tracking; the entire provider subtree is invalidated | Stable values that rarely change (context, analytics instances) |
| `compositionLocalWithHostDefaultOf(key = ...)` | **Provided by the host at runtime** (Android goes through `ViewTreeHostDefaultKey`; other platforms register their own) | Similar to `compositionLocalOf` | Services in KMP / multiplatform libraries that need a "host-supplied default" (focus, clipboard, view-tree owner equivalents, etc.) |

### 3.3 When to choose it, when not to

- **Choose**: You are writing a KMP library, do not want to pull `compose-ui` into `commonMain`, but need the CompositionLocal to be able to resolve its default automatically from the View tree on Android.
- **Choose**: The library needs to reuse the same `CompositionLocal` declaration across multiple hosts (Android / Desktop / iOS), letting each host register its own default.
- **Avoid**: You are only using it inside an Android-only app module where callers always explicitly provide the value via `CompositionLocalProvider(...) { }` — in that case `compositionLocalOf` / `staticCompositionLocalOf` is more direct and there is no need to introduce the host-key concept.

Reference:
- Compose Runtime release notes: https://developer.android.com/jetpack/androidx/releases/compose-runtime
- April '26 release blog: https://developer.android.com/blog/posts/whats-new-in-the-jetpack-compose-april-26-release

---

## 4. References

- What's new in the Jetpack Compose April '26 release: https://developer.android.com/blog/posts/whats-new-in-the-jetpack-compose-april-26-release
- Android Developers Blog mirror: https://android-developers.googleblog.com/2026/04/jetpack-compose-april-2026-updates.html
- Compose UI release notes: https://developer.android.com/jetpack/androidx/releases/compose-ui
- Compose Runtime release notes: https://developer.android.com/jetpack/androidx/releases/compose-runtime
- Preview your UI with composable previews: https://developer.android.com/develop/ui/compose/tooling/previews
- `PreviewWrapper` API reference: https://developer.android.com/reference/kotlin/androidx/compose/ui/tooling/preview/PreviewWrapper
- Pointer input in Compose: https://developer.android.com/develop/ui/compose/touch-input/pointer-input
- Understand gestures: https://developer.android.com/develop/ui/compose/touch-input/pointer-input/understand-gestures
- Compose testing overview: https://developer.android.com/develop/ui/compose/testing
- Testing APIs: https://developer.android.com/develop/ui/compose/testing/apis
- `SemanticsNodeInteraction` API reference: https://developer.android.com/reference/kotlin/androidx/compose/ui/test/SemanticsNodeInteraction
