# Plan — Native UX and platform interop (customer app)

Status: v1 · 2026-10-30 · `task-planner`. Implements the decision in [Docs/architecture/06-customer-app-architecture.md](../../Docs/architecture/06-customer-app-architecture.md) ("Native UX and platform interop") and the row in [01-tech-stack.md](../../Docs/architecture/01-tech-stack.md).

## Goal
The mobile app feels native on iOS and Android (navigation, controls, pickers, haptics, system chrome, text scaling) while the PWA keeps the Material look, all from the one Flutter codebase. Native interop (`ffigen`/`objective_c`, `jnigen`/`jni`) is proven on a small case and sits behind core interfaces with a web fallback, ready for the phase 1b capabilities.

## Flow (what changes in the code)
| Step | Today | Status |
|---|---|---|
| App shell | `MaterialApp.router`, one `ThemeData`, Material page transitions everywhere (`lib/app/app.dart`, `core/design/app_theme.dart`) | change |
| Platform detection | none; no `Platform`/`defaultTargetPlatform` use in `lib/` | new (`PlatformStyle` in `core/design`) |
| Kit controls | `AppSwitch`, `showAppBottomSheet` (Material modal sheet), `AppSegmentedControl`, `AppTextInput` are Material-only | change |
| Kit navigation and dates | `AppTopBar`, `AppBottomNav`, `AppCalendar`, `DateSelector` are Material-only | change |
| Haptics, native calls | none | new (`Haptics` interface in `core/`; native spike) |
| Web/PWA | Material look | unchanged (explicit: web never uses the iOS look, even on iOS Safari) |

## Screens and states
No new screens. Every existing kit component keeps all its states (default/selected/disabled/loading/error), semantics and Khmer/Vietnamese rendering; each gets an iOS and an Android variant.

## Data and API
None. No contract or backend change.

## Gaps and decisions
- **No iOS-specific Figma frames.** Figma has one design. Decision: keep brand tokens (colours, type, radius) and change only platform behaviour and shape of system-like controls; verify on device. No Figma work blocks this plan.
- **Overlap with the booking tasks and `App-ui-kit-*`:** they consume kit components; this plan edits the kit internals, not the public APIs (display-value parameters stay). Goldens of the kit change, so the new tasks own updating them.
- **`PlatformStyle` must be testable:** it reads `Theme.of(context).platform`, so widget tests and goldens can force `TargetPlatform.iOS` or `android` without real devices. Web is detected with `kIsWeb` and always resolves to the Material look.
- **Architecture test gains a rule:** `Platform`, `dart:io` platform checks and `defaultTargetPlatform` are allowed only in `core/` and `shared/ui_kit`.
- **Interop spike target:** the confirmation haptic (booking sent). It is real native-feel value, small, and exercises both toolchains and the platform-thread rule. Flutter's built-in `HapticFeedback` already works, so the spike's value is validating the toolchain, CI cost and threading; if the verdict is no-go, production keeps `HapticFeedback` and real native needs use plugins.
- **Spike overlaps `App-flavors-and-build-config`** (`android/app/build.gradle.kts`, `ios/`): it is sequenced after it.
- **Phase 1b capabilities** (secure token storage, push, share, biometrics, calendar) stay in the backlog until the spike gives a verdict; each is plugin-first per the architecture doc.

## Open questions (planning does not wait)
| # | Question | Recommendation |
|---|---|---|
| 1 | Does the owner want iOS-specific Figma frames? | No. Brand tokens stay shared; review the iOS look on a real device |
| 2 | Cupertino or Material pickers on iOS for dates? | Cupertino wheel for time/date-only; keep the Material range calendar for the departure/return flow if the wheel cannot do range selection (decided in the task) |
| 3 | Is the spike's capability (haptic) the right one? | Yes; swap for the first phase 1b need if the owner prefers |
| 4 | iOS minimum version and Android minSdk (jnigen/objective_c need recent ones) | Use the Flutter defaults at scaffold time; record in `customer-app/CLAUDE.md` |

## Task breakdown
Sizes: S ≤ 1 day · M 1–2 days.

| Round | Task | Repo | Depends on | Tier | Size |
|---|---|---|---|---|---|
| N1 | `App-platform-style` | customer-app | – | T2 | M |
| N2 | `App-adaptive-controls` | customer-app | platform-style | T2 | M |
| N2 | `App-adaptive-navigation` | customer-app | platform-style | T2 | M |
| N2 | `App-native-interop-spike` | customer-app | platform-style, `App-flavors-and-build-config` | T2 | M |
| N3 | `App-native-feel-device-qa` | customer-app | adaptive-controls, adaptive-navigation | T1 | S |

**Parallel:** the three N2 tasks run in parallel (different folders: controls vs navigation/dates vs `core/native` + native folders). Only `App-adaptive-controls` and `App-adaptive-navigation` both touch kit goldens, in different component folders; they must not touch the same files. N1 first because everything reads `PlatformStyle`. The spike waits for the flavors task because both edit the Android/iOS build files.
Later wave (not scheduled): `Tasks/1-backlog/App-native-capabilities.md`.

## Out of scope
SwiftUI/Compose widgets, KMP, separate native apps; Figma iOS frames; any phase 1b capability beyond the spike; the PWA look (unchanged); the unmaintained `dart_native` package.
