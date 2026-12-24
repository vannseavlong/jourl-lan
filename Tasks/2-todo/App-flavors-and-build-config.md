# App-flavors-and-build-config — Environments: flavors for Android/iOS, per-environment config

- **ID:** T-0006
- **Owner:** owner (agent: Claude)
- **Claimed by:** none
- **Started / updated:** – / 2026-10-29
- **Due:** none
- **Depends on:** `App-foundation-scaffold`
- **Tier:** T3 · release/build configuration files and app identifiers
- **Size / round:** M / R8 of `Tasks/_plans/App-static-prototype.md`
- **Touches:** customer-app: `android/app/build.gradle.kts`, `ios/` (schemes, xcconfig), `config/*.json`, `.vscode/launch.json`, `tool/`, web build scripts

## Goal
Three environments (dev, preview, prod) that can be installed side by side and are impossible to confuse, with all public configuration kept out of code.

## Docs and design
- Architecture: `Docs/architecture/06-customer-app-architecture.md` · Plan: `Tasks/_plans/App-static-prototype.md`

## Done when
- [ ] Android `productFlavors` dev / preview / prod: own application id suffix, app label ("CN12 VIP Dev" …), launcher icon badge, signing config placeholders (no keys in the repo)
- [ ] iOS schemes + `xcconfig` per flavor: own bundle id, display name, icon, build settings; verified with `flutter build ios --flavor` (no-codesign)
- [ ] Public per-environment values in `config/dev.json`, `config/preview.json`, `config/prod.json` used via `--dart-define-from-file`; web builds use the same files; no secrets in them
- [ ] `AppConfig` reads the new values (environment, data source, API base URL, analytics/monitoring ids as public keys); a visible environment banner in non-prod builds
- [ ] Version scheme documented (semantic name + monotonically increasing build number from CI) and applied by the build scripts
- [ ] VS Code launch configs and `tool/` scripts: `run`, `build_android`, `build_ios`, `build_web` per flavor
- [ ] Docs: build matrix, how to add a flavor, what must never go into config files
- [ ] Definition of Done in doc 06 met

## Gates (T3)
- G1 · G2 · G3 (new + edge cases) · G4 · G5 strict review · G6 security review · G7 · G8 · G9 owner review (review pack + demo) · G10 release plan (rollback, who monitors) · G11 changelog
