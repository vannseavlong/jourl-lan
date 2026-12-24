# App-native-interop-spike — Native interop spike: ffigen + jnigen behind a core interface

- **ID:** T-0024
- **Owner:** owner (agent: Claude)
- **Claimed by:** none
- **Started / updated:** – / 2026-10-30
- **Due:** none
- **Depends on:** `App-platform-style`, `App-flavors-and-build-config` (both edit `android/` and `ios/` build files)
- **Tier:** T2 · new dependencies and native build setup (re-tier to T3 if signing or release files change)
- **Size / round:** M / N2 of `Tasks/_plans/App-native-ux.md`
- **Touches:** customer-app: `lib/core/native/` (interface + web/no-op impl), `lib/core/haptics/` (native impl), `tool/gen_native.dart`, `pubspec.yaml`, `ios/`, `android/` native bindings only, docs

## Goal
Prove the official interop path end to end on one small capability (the confirmation haptic): iOS through `ffigen` + `objective_c`, Android through `jnigen` + `jni`, behind the `Haptics` interface with a web fallback, and write a go/no-go.

## Docs and design
- Architecture: `Docs/architecture/06-customer-app-architecture.md` ("Native UX and platform interop") · Plan: `Tasks/_plans/App-native-ux.md` · Tokens: `Docs/architecture/04-frontend.md`

## Done when
- [ ] iOS: `UINotificationFeedbackGenerator` bound with `ffigen`/`objective_c` (generator script, not YAML); called on the platform thread, no blocks created for other isolates
- [ ] Android: `Vibrator`/`VibrationEffect` bound with `jnigen`/`jni`; JDK requirement and `dart run jni:setup` documented
- [ ] Both are one implementation of `Haptics` chosen in `core_providers.dart`; web and tests use the no-op; features and views do not change
- [ ] Generated bindings are not committed; `tool/bootstrap.sh` regenerates them; versions pinned in the lockfile
- [ ] Tests: fake of the interface, plus a manual device check on one real iPhone and one real Android phone, recorded in the task
- [ ] Verdict written in doc 06 (go / no-go, build time and CI cost, binary size delta, tooling pain, threading findings). No-go means production keeps `HapticFeedback` and plugins; the native code is removed
- [ ] Ask-first: confirm LLVM/Xcode/JDK installs with the owner before changing the machine setup
- [ ] Definition of Done in doc 06 met

## Gates (T2)
- G1 scope · G2 static checks · G3 tests (fake + device check) · G4 run on real devices · G5 code review by a separate agent · G6 security review (new native code and dependencies) · G7 docs sync · G8 commit message · G11 changelog
