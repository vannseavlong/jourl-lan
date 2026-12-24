# App-platform-style — PlatformStyle helper, adaptive app shell and haptics port

- **ID:** T-0021
- **Owner:** owner (agent: Claude)
- **Claimed by:** none
- **Started / updated:** – / 2026-10-30
- **Due:** none
- **Depends on:** none
- **Tier:** T2 · edits shared theme/app shell and adds an architecture-test rule
- **Size / round:** M / N1 of `Tasks/_plans/App-native-ux.md`
- **Touches:** customer-app: `lib/core/design/` (new `platform_style.dart`), `lib/core/haptics/`, `lib/core/di/core_providers.dart`, `lib/app/app.dart`, `test/architecture/`, `test/` mirrors, `CLAUDE.md`

## Goal
One place decides the platform look, and the app shell behaves natively: iOS swipe-back and Cupertino page transitions, platform scroll physics, system bars, and a `Haptics` interface. Web always resolves to the Material look.

## Docs and design
- Architecture: `Docs/architecture/06-customer-app-architecture.md` ("Native UX and platform interop") · Plan: `Tasks/_plans/App-native-ux.md` · Tokens: `Docs/architecture/04-frontend.md`

## Done when
- [ ] `PlatformStyle` in `core/design`: resolves `ios` / `android` / `web` from `Theme.of(context).platform` and `kIsWeb`; web is always Material, even on iOS Safari; tests can force a platform
- [ ] `ThemeData.pageTransitionsTheme`: Cupertino transitions and swipe-back on iOS, Material on Android/web; works with `go_router` and the booking flow outside the shell
- [ ] Platform scroll physics (bouncing on iOS, clamping on Android) and text-selection/keyboard behaviour per platform; status/navigation bar styling follows the screen
- [ ] `Haptics` interface in `lib/core/haptics/` (selection, success, warning) with a Flutter `HapticFeedback` implementation and a no-op for web and tests, provided through `core_providers.dart`
- [ ] Architecture test: `Platform`, `defaultTargetPlatform` and `dart:io` platform checks only in `core/` and `shared/ui_kit`; fails otherwise
- [ ] Unit/widget tests for the resolver and transitions on forced iOS and Android; dynamic type at 1.3 and reduced motion respected
- [ ] `customer-app/CLAUDE.md` lists how to test with a forced platform; doc 06 section matches the code
- [ ] Definition of Done in doc 06 met

## Gates (T2)
- G1 scope · G2 static checks · G3 tests · G4 run on iOS simulator + Android emulator + Chrome · G5 code review by a separate agent · G7 docs sync · G8 commit message · G11 changelog
