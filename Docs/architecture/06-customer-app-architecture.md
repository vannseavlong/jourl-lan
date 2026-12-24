# Customer app architecture (Flutter app + PWA)

Status: draft v1 · 2026-10-29. Single home for **how `customer-app/` is built**. Product behaviour: [../requirements/01-customer-app-pwa.md](../requirements/01-customer-app-pwa.md). Tokens: [04-frontend.md](04-frontend.md). Stack: [01-tech-stack.md](01-tech-stack.md).

## One codebase, one architecture
The mobile app and the PWA are the **same Flutter project** (same UI). There is not one architecture for the app and another for the web. The structure is:

> **Feature-first folders, MVVM inside every feature, clean layering between UI, domain and data.**

- *Feature-first* (what the PWA/web team expects): code is grouped by product feature, not by technical type.
- *MVVM* (Flutter's recommended app architecture): every screen = a **View** (dumb widgets) + a **ViewModel** (state + commands) over **Repositories** (single source of truth) and **Services/data sources**.

## Layers and dependency rule

```
View (widgets)  →  ViewModel  →  Repository (interface, domain)  ←  Repository impl  →  Data source
 presentation        presentation      domain                            data              data
```

- **View**: builds widgets from an immutable UI state; sends user intents to the ViewModel; contains **no business logic**, no repository calls, no `data/` imports.
- **ViewModel**: a Riverpod `Notifier`/`AsyncNotifier` that owns UI state, validation orchestration and commands; calls repositories and domain services; no widgets, no `BuildContext`.
- **Domain**: pure Dart: entities, value objects, validators, repository **interfaces**, use cases only where logic is non-trivial or shared. No Flutter imports, no JSON, no HTTP.
- **Data**: repository implementations and data sources. Today `fake_*` (in-memory, static data); later `api_*` (generated client). Maps data ↔ domain models. Swapping fake → API is a change in one `providers.dart` per feature, nothing else.
- **Core / Shared**: cross-cutting building blocks (see below).

Allowed imports (enforced by `test/architecture_test.dart`, which fails CI on violations):

| From | May import |
|---|---|
| `core/` | `core/` and packages only (never `features/`, `shared/`, `app/`) |
| `shared/` | `core/`, `shared/` |
| `features/x/domain` | pure Dart packages (`meta`, `freezed_annotation`, `collection`), `core/` except `core/di`, **any feature's `domain`**. No Flutter, Riverpod or router |
| `features/x/data` | own `data`, **any** `domain`, `core/`, and other features' `data/providers.dart` (composition only). No UI or router packages |
| `features/x/presentation/view_models` | `core/`, any `domain`, own `data/providers.dart` only, **other features' `view_models`** (shared state such as the booking draft). No widgets, no UI/router packages |
| `features/x/presentation/views` and `widgets` | `core/`, `shared/`, any `domain` (for display types), **own** view models/views/widgets. Never `data/`, never other features' `presentation` |
| `app/`, `main.dart`, `bootstrap.dart` | everything (composition root only) |

All imports are `package:` imports (no relative imports). The scan also fails on `print`, `Colors.*`/`Color(0x…)` outside `core/design`, `TODO` without a task id, files outside the structure, and wrong file suffixes (`_view`, `_view_model`/`_state`, `fake_`/`api_` only in `data/`, repository interfaces only in `domain/`).

A feature never reaches into another feature's `data` or `presentation`. Shared UI goes to `shared/ui_kit`; shared logic goes to a feature's `domain` that others may read.

## Folder structure

```
customer-app/
  lib/
    main.dart                    # entry: bootstrap + runApp
    bootstrap.dart               # error zones, logging, URL strategy, ProviderScope
    app/
      app.dart                   # MaterialApp.router, theme, locale
      router/                    # go_router: routes, guards, shell (tabs), deep links
      di/                        # app-level providers (router, locale)
    core/
      config/                    # AppConfig (env via --dart-define), AppEnvironment, DataSource switch
      di/                        # core providers: config, key-value store, logger, analytics, clock
      design/                    # tokens (colors, spacing, radius, typography, elevation), ThemeData
      l10n/                      # ARB files + generated localizations, locale controller
      error/                     # AppException, Failure, Result<T>
      logging/                   # AppLogger (no PII), redaction
      storage/                   # KeyValueStore interface (+ shared_preferences impl)
      format/                    # money, date, number formatting per locale
      analytics/                 # AnalyticsService interface (no-op now)
      utils/
    shared/
      ui_kit/                    # reusable widgets (Button, TextInput, …), one folder per component
      widgets/                   # layout helpers (ResponsiveFrame, SafeScaffold)
    features/
      explore/  search/  vehicle/  booking/  trips/  help/  profile/  catalog/
        domain/                  # entities, value objects, repository interfaces, validators
        data/                    # fake_*_repository.dart, (later api_*), providers.dart, mappers
        presentation/
          views/                 # *_view.dart (screens)
          view_models/           # *_view_model.dart + *_state.dart
          widgets/               # feature-specific widgets
  test/                          # unit + widget + golden + architecture tests, mirrors lib/
  integration_test/              # end-to-end flows against fake data
  web/                           # PWA: manifest, icons, index.html, _headers (security headers)
  assets/ (images, fonts)        # bundled; no runtime font/CDN downloads
  tool/                          # bootstrap.sh, check.sh, build_web.sh, serve_web.py, git hooks (secret scan)
  analysis_options.yaml
```

`catalog` holds shared reference data and search/quote entities (cities, routes, vehicle options, quotes) used by `explore`, `search`, `vehicle` and `booking` through its **domain**.

## State management
- **Riverpod** (`flutter_riverpod`). ViewModels are `Notifier`/`AsyncNotifier` classes; UI state is an immutable class (`freezed`) with explicit loading/data/error variants.
- Providers are declared next to what they provide (`providers.dart` in `data/`, `*_view_model.dart` in presentation). Repositories are injected through providers so tests override them.
- The **booking draft** (route, dates, passengers, selected option, pickup, passengers, checklist) lives in `features/booking/presentation/view_models/booking_draft_view_model.dart`, persists locally (24 h) through `KeyValueStore`, and is cleared after submit.
- No global mutable singletons. No `setState` for anything beyond local ephemeral UI (animations, focus).

## Navigation (PWA-friendly)
`go_router` with path URLs (`/`, `/search`, `/vehicle/:optionId`, `/book/pickup`, `/book/journey`, `/book/passenger`, `/book/checklist`, `/book/review`, `/book/done/:ref`, `/trips`, `/trips/:ref`, `/help`, `/profile`). Tabs are a `StatefulShellRoute` (bottom nav, state kept per tab); the booking flow sits outside the shell (no bottom nav). Route parameters are parsed and validated in one place; unknown/invalid links go to a safe fallback. Browser back/refresh/deep links must work.

## Native UX and platform interop
Goal: the mobile app must *feel* native on iOS and Android. Flutter draws its own pixels, so this is done in two ways, not by switching to native widgets.

**1. Adaptive UI (what the traveller sees).** `shared/ui_kit` components pick the platform look through one `PlatformStyle` helper in `core/design` (tokens stay shared). Per platform: navigation transitions and the iOS swipe-back gesture, scroll physics, pickers (Cupertino date/time wheel on iOS, Material pickers on Android), dialogs and action sheets, text-selection and keyboard behaviour, haptics, system back, status/nav bar styling, dynamic type and reduced-motion. Web/PWA uses the Material look. Views never check `Platform`; only the kit and `core/` do.

**2. Native interop (what the app can do).** Order of preference:
1. A maintained, first-party or widely used plugin (push, location, secure storage, share, biometrics, url_launcher).
2. Our own binding through `package:ffigen` + `objective_c` (iOS, Swift via an `@objc` wrapper) or `package:jnigen` + `jni` (Android, Java/Kotlin). `jnigen` is still experimental: pin versions and keep the surface small.
3. MethodChannel only where 1 and 2 are not practical.
Never use the third-party `dart_native` package (unmaintained).

**Rules.** Native calls live only in `data/` data sources or `core/` services behind a Dart interface (same rule as any I/O), with a web implementation or a safe fallback for the PWA (conditional import). Apple UI APIs run on the platform thread; callbacks use listener blocks, never a block created for another isolate. Each native binding has a test with a fake of its interface, and an integration check on a real device. No native code handles PII beyond what the plugin needs.

**Out of scope for now.** Truly native widgets (SwiftUI/Compose) would mean separate apps or KMP and give up the shared PWA. Revisit only if adaptive UI misses the UX bar on real devices.

## Errors, results and logging
Repositories return `Result<T>` or throw typed `AppException`s mapped to `Failure`s; ViewModels convert them to UI state with a **translatable message key**, never a raw exception string. `AppLogger` redacts personal data; nothing PII-like is logged or sent to analytics.

## Internationalisation (en, km, vi)
ARB files per locale generate typed localizations (`flutter gen-l10n`). No hard-coded user text, no sentence concatenation (use ICU placeholders/plurals). Fonts are **bundled assets** (Inter for Latin/Vietnamese, Noto Sans Khmer for Khmer) so web and offline render correctly. Locale resolution: saved choice → device locale if supported → English. Formatting (money, dates, numbers) through `core/format` only: Western digits in every language, money always `$95.00`-shaped (zero-decimal currencies are whole numbers), times in Indochina Time (UTC+7).

## Theming and the UI kit
Tokens ([04-frontend.md](04-frontend.md)) live as typed constants in `core/design`; one `ThemeData` is built from them. Widgets never hard-code colours, sizes or text styles; they read the theme/tokens. Each UI-kit component: lives in `shared/ui_kit/<component>/`, has all states from the Figma component (default/selected/disabled/loading/error), accessibility semantics, golden tests (English and Khmer), and a story in the **component gallery** (`/_kit`, registered only in non-release builds; open it from a dev run and switch the language at the top). UI-kit components take **display values** (already localised and formatted strings, numbers, small enums), never domain models or repositories: `shared/` may import only `core/` and `shared/`, and the feature's widget maps its domain data to the component (for example `RideOption` → `VehicleCard`). When the traveller erases their data, `core/di/data_erasure.dart` raises a signal; every view model that keeps a copy in memory (booking draft, profile, later My Trips) watches it and starts over, so features never call each other's view models. Images go through `SafeImage` (bundled asset or `https://` only, placeholder while loading or on error). Skeleton placeholders stop pulsing when the system asks for reduced motion. Icons come from the SVG set in `assets/icons/` through `AppIcon`/`AppIcons`; add an icon by adding the file and an enum value (a test fails if they diverge).

## Testing
| Level | What | Tooling |
|---|---|---|
| Unit | domain validators, formatters, view models (with fake repos), fare/fake logic | `flutter_test`, `mocktail` |
| Widget | each view in loading/empty/error/success; kit components | `flutter_test` |
| Golden | kit components, key screens in en + km | `matchesGoldenFile` with bundled fonts |
| Architecture | import rules, naming, no `print`, no hard-coded colours | `test/architecture_test.dart` |
| Integration | full booking path, tab navigation, language switch, refresh/deep-link | `integration_test` against fake data |
| Accessibility | semantics labels, tap targets ≥ 44, contrast tokens, text scale 1.3 | widget tests + checklist |
Coverage target: ≥ 80 % on `domain` and `view_models`; no coverage chase on pure layout.

## Code standards
- `analysis_options.yaml`: `flutter_lints` plus strict mode (`strict-casts`, `strict-inference`, `strict-raw-types`) and extra rules (`prefer_const_*`, `require_trailing_commas`, `unawaited_futures`, `avoid_print`, `always_declare_return_types`, `use_build_context_synchronously`, `public_member_api_docs` on `core/` and `shared/`). `dart format` enforced. Zero analyzer warnings.
- Files: `snake_case`; suffixes `_view`, `_view_model`, `_state`, `_repository` (interface), `fake_*_repository` / `api_*_repository`, `_mapper`, `_validator`. One public class per file. Barrel files only at feature `domain/` boundaries.
- Small widgets (< ~150 lines per `build` tree), extract named widgets, `const` everywhere possible. No business rules in widgets.
- Comments explain *why*; public APIs in `core/` and `shared/` have doc comments. No dead code, no TODO without a task id.
- Generated code (`*.g.dart`, `*.freezed.dart`) is not committed; `tool/bootstrap.sh` runs `pub get` and `build_runner`.

## Secure development lifecycle (SSDLC)
| Stage | Controls in this app |
|---|---|
| Requirements | Abuse cases written with each feature (e.g. tampered links, bad inputs, replayed submits); privacy: no passport data, minimal PII |
| Design | Lightweight threat model kept in this doc (below); trust boundary = browser/app ↔ API; all input validated in domain validators and again by the API |
| Build | Strict lints, pinned dependencies (lockfile committed), no secrets in code or assets (public config only via `--dart-define`), secret scanning pre-commit hook, no `dart:mirrors`/`eval`, no logging of PII, secure storage abstraction for tokens (phase 1b) |
| Test | Unit/widget/integration + architecture tests; security cases in tests: invalid deep links, oversized/invalid input, XSS-style strings rendered as text, double-submit idempotency |
| Review | Every task passes the gates in `Tasks/PIPELINE.md`; reviewer checklist below |
| Release (web) | Built with `--no-web-resources-cdn` (CanvasKit self-hosted, so the CSP stays strict); a WebAssembly dry run passes (`--wasm` is an option to evaluate for performance). `web/_headers` ships CSP, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`, HSTS (at host); service worker scope and versioning reviewed; dependency vulnerability scan (OSV) before release; SBOM listed from `pubspec.lock` |
| Operate | Error monitoring without PII; dependency updates monthly; incident notes in the task/changelog |

**Threat model (customer app, summary):**
| Asset / threat | Control |
|---|---|
| Traveller contact data (name, phone, email) exposure | Not logged; not stored beyond the draft/trip cache; cleared on submit/logout; storage abstraction; HTTPS only |
| Tampered deep links / route params | Central parsing + validation; fallback screen |
| Price tampering | Client never computes final price in production; server quote is authoritative (static build labels fares "simulated") |
| Double submit / replay | Idempotency key per submit; button loading lock |
| XSS in rendered content (CMS text) | Render as text only; no HTML rendering |
| Malicious service-worker/cached assets | Versioned SW, update prompt, integrity from build, strict CSP |
| Dependency compromise | Lockfile, reviewed updates, OSV scan |
| Fake "confirmed" status | Status only from server data; UI never infers success |

**Reviewer checklist (G5/G6):** layering and import rules respected; no business logic in views; all states covered; strings localised in all 3 languages; accessible (semantics, targets, contrast); no PII in logs/analytics; inputs validated; errors user-friendly; tests meaningful; no new dependency without reason; docs updated.

## Definition of done (per task)
Analyzer clean and formatted · tests written and green (including architecture test) · runs on Chrome (and one mobile target when relevant) and matches the Figma frame · en/km/vi verified · accessibility checks · docs/ARB/CLAUDE.md updated · review gates for its tier passed.

## Evolving to the real backend
1. Generate the Dart client from `Docs/api` OpenAPI; add `api_*_repository` next to each `fake_*`.
2. Switch `DataSource` per feature in `providers.dart` (config flag), keep fakes for tests/demo mode.
3. Add token storage (`flutter_secure_storage` on mobile, in-memory + refresh on web), OTP flows, error mapping by API `code`.
No ViewModel or View changes should be required — if they are, the layering was wrong and is fixed first.
