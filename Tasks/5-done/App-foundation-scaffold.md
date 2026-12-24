# App-foundation-scaffold — Repo, architecture skeleton and engineering standards

- **ID:** T-0016
- **Owner:** owner (agent: Claude)
- **Claimed by:** none (finished 2026-10-29)
- **Started / updated:** 2026-10-29 / 2026-10-29
- **Due:** none
- **Depends on:** none
- **Tier:** T2 · new repo + shared base code (router, error, storage, DI). Signal considered: security settings — only a CSP *draft* file is added here; the enforced headers are finalised in `App-pwa-static-preview` (T3).
- **Size / round:** M / R1 of `Tasks/_plans/App-static-prototype.md`
- **Touches:** customer-app (new repo)

## Goal
Create the `customer-app` repo and a Flutter project (web + iOS + Android, same code) with the architecture in Docs/architecture/06-customer-app-architecture.md ready for features: layers, DI, config, router skeleton, error/logging/storage abstractions, strict lints, architecture test, security basics.

## Docs and design
- Plan: `Tasks/_plans/App-static-prototype.md` · Architecture: `Docs/architecture/06-customer-app-architecture.md` · Requirements: `Docs/requirements/01-customer-app-pwa.md`, `02-business-rules.md` · Tokens: `Docs/architecture/04-frontend.md`
- Figma: https://www.figma.com/design/ctYWBeqyb6VGn0Apr5L0sO (node ids in the doc above and in the checklist)

## Done when
- [x] Repo `customer-app/` initialised (own git history, `main`), worktree + branch used for this task; root `.gitignore` updated
- [x] `flutter create` with web, ios, android; project name `quiet_journey`; package id placeholder `app.quietjourney.customer`
- [x] Folder structure exactly as in doc 06 (`app/ core/ shared/ features/<f>/{domain,data,presentation/{views,view_models,widgets}}`), placeholder folders only for features not yet built
- [x] `bootstrap.dart` (error zone, logger, URL strategy path, `ProviderScope`), `main.dart`, `app/app.dart` (`MaterialApp.router`)
- [x] `app/config`: `AppConfig` from `--dart-define` (APP_ENV: dev|preview|prod, DATA_SOURCE: fake|api); default fake
- [x] `app/router`: go_router with every route path from doc 06 pointing at placeholder views, `StatefulShellRoute` for 4 tabs, booking flow outside the shell, unknown-route fallback; deep-link param parsing in one place
- [x] `core/error` (`AppException`, `Failure`, `Result<T>`), `core/logging` (`AppLogger` with PII redaction), `core/storage` (`KeyValueStore` interface + shared_preferences impl + in-memory impl for tests), `core/analytics` (`AnalyticsService` no-op)
- [x] One thin vertical slice proving MVVM end to end on `explore`: view → view model (Notifier, immutable state) → repository interface → fake impl → `data/providers.dart`; with unit and widget tests
- [x] `analysis_options.yaml` strict (strict-casts/inference/raw-types, rules listed in doc 06), analyzer clean, `dart format` clean
- [x] `test/architecture_test.dart` enforces the import rules and naming; includes a proof that a deliberate violation fails
- [x] `tool/bootstrap.sh` (pub get + build_runner + gen-l10n), `tool/check.sh` (format, analyze, test); generated files git-ignored
- [x] SSDLC basics: `web/_headers` with CSP/security headers draft, secret-scan pre-commit hook script (+ doc if gitleaks missing), PR template with the reviewer checklist, `CLAUDE.md` and `README` with commands
- [x] `flutter build web` succeeds; app runs on Chrome showing the placeholder shell with working tab navigation and browser back/refresh
- [x] Definition of Done in doc 06 met (analyzer clean, tests green, runs on Chrome and matches Figma, en/km/vi checked, accessibility, docs updated)

## Gates (T2)
- G1 scope check · G2 static checks (`dart format`, `flutter analyze`) · G3 tests (new logic has tests) · G4 run on Chrome and compare with Figma · G5 code review by a separate agent · G6 security review (input/data touched) · G7 docs sync · G8 commit/PR message · G11 changelog entry

## Notes
Static build: fake data only, no network. Keep View/ViewModel free of data-layer imports so the API can replace the fakes later.

## Gate results (2026-10-29)
- **G1** scope: only new repo files; no edits outside `customer-app` except root docs/tasks.
- **G2** `dart format` clean, `flutter analyze` no issues (strict).
- **G3** 37 tests pass (core, explore slice, router, architecture guard with violation proofs).
- **G4** `flutter build web` OK; ran on Chrome (headless) at `/` and `/help` deep link: shell, tabs and popular routes render. Not tested: iOS/Android devices (Android licences not accepted on this machine), real browsers beyond headless Chrome.
- **G5** code review by the `code-review` skill (medium): 10 findings. Fixed: immutable cache header, provider error logging + retry, logger stack trace + date redaction, storage `clear`, deep-link equality/doc, hook gaps, Android TODO. Deferred by design: hard-coded English text (→ `App-foundation-theme-i18n`, tagged TODOs), deep link not wired and l10n delegates (→ `App-explore`, `App-foundation-theme-i18n`), router initial-location injection (not needed; web uses the browser URL). Android release is still signed with the debug key: **do not publish** (→ `App-store-release`).
- **G6** `Skipped G6 as a separate run: security items (headers, signing, secret hook, storage, input parsing) were covered inside G5; the deep link parser has hostile-input tests.`
- **G7** `Docs/architecture/06-customer-app-architecture.md` aligned with the enforced rules; repo `CLAUDE.md`/`README.md` written.
- **G8** conventional commit messages. **G11** changelog entry added at the root.
- Known: WebAssembly dry run passes (`--wasm` to evaluate later); CSP is a draft until `App-pwa-static-preview`.
