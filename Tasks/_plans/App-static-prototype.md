# Plan — Customer app + PWA, static first

Status: v1 · 2026-10-29 · `task-planner`. Re-sequences the App track of `Cross-product-master-plan.md`: the **customer app and PWA are built first, with static (fake) data**, so the team can see and click the real product before any backend or infrastructure exists. The backend starts after the team has reviewed the static preview.

## Goal
A working Flutter app + PWA (same code) of the whole customer experience in English, Khmer and Vietnamese, running on fake in-memory data behind repository interfaces, built on an architecture the next developer can extend: **feature-first folders, MVVM inside each feature, clean layers, secure-by-default** ([../../Docs/architecture/06-customer-app-architecture.md](../../Docs/architecture/06-customer-app-architecture.md)).

## What "static" means
- Data comes from `fake_*` repositories (in-memory, seeded from the design's mock data, persisted locally so refresh keeps your trips). No network, no accounts, no OTP, no real payments.
- Fares are computed by the fake layer using the business rules ([../../Docs/requirements/02-business-rules.md](../../Docs/requirements/02-business-rules.md) §3–5) and labelled "simulated".
- Everything the user sees is the real UI. Replacing fake with API later is a change in one `providers.dart` per feature (no View/ViewModel changes).
- A **preview-only tools menu** (hidden in production builds) lets reviewers simulate "ops confirmed" or "cancelled" on a trip, to see every status.

## Flow (all new — nothing exists in code)
Explore → Search Results → Vehicle Details → Pickup & Drop-off → Journey → Passenger → Checklist → Review → Request received (Pending) → My Trips → Trip Details; plus Help, Profile, language switching, empty/loading/error states. Screens, states and rules: [../../Docs/requirements/01-customer-app-pwa.md](../../Docs/requirements/01-customer-app-pwa.md). Figma: file `ctYWBeqyb6VGn0Apr5L0sO`.

## Decisions (from the docs and your instructions)
1. **One Flutter codebase for app and PWA, one architecture:** feature-first + MVVM (your "MVVM for the app, feature-based for the PWA" both hold in a single structure).
2. State management Riverpod (ViewModels as `Notifier`s), `go_router` for path URLs, `freezed` for immutable models, ARB for i18n; fonts bundled (Inter, Noto Sans Khmer).
3. Import rules are **enforced by an architecture test**, not by convention.
4. Booking draft persists locally; browser back/refresh/deep links work.
5. My Trips has **no verification in the static build** (OTP arrives with the backend).
6. Images are the AI-generated placeholders from the Figma file (flagged for replacement).
7. Digits: Western Arabic numerals in all three languages (prices, dates, phone numbers) for clarity; revisit with native reviewers.
8. Generated code is not committed; `tool/bootstrap.sh` regenerates it.
9. SSDLC controls are part of the foundation tasks (lint strictness, security headers, secret scan, threat model, reviewer checklist), not a later add-on.

## Gaps
- Figma lacks: language picker, offline/error screen, cancel sheet, change-request sheet, delete-account flow, Khmer/Vietnamese layouts → `App-design-gaps` (runs in parallel with the scaffold; features that need a frame wait for it).
- Hosting for the team preview is not chosen (needed only for `App-pwa-static-preview`; local `flutter run`/build serve works before that).
- Flutter Web performance on low-end Android is unknown → measured in `App-static-e2e-qa`.

## Open questions (planning does not wait)
| # | Question | Recommendation |
|---|---|---|
| 1 | Where should the team preview be hosted? | Cloudflare Pages (free, matches the target hosting; password-protect with Cloudflare Access) |
| 2 | Package id / bundle id for mobile builds | `app.quietjourney.customer` placeholder until the domain/name is final; renaming is a one-time task |
| 3 | Digit style in Khmer | Western digits (see decision 7) |

## Task breakdown
Sizes: S ≤ 1 day · M 1–2 days. Max 3 tasks in parallel; tasks that share the router, theme, ARB files or the booking draft go in sequence.

| Round | Task | Tier | Size | Depends on | Notes |
|---|---|---|---|---|---|
| R1 | `App-foundation-scaffold` | T2 | M | – | Repo, architecture skeleton, lint, architecture test, SSDLC basics |
| R1 | `App-design-gaps` | T0 | M | – | Figma only; runs in parallel |
| R2 | `App-foundation-theme-i18n` | T2 | M | scaffold | Tokens → theme, fonts, en/km/vi, formatters |
| R2 | `App-foundation-data-fakes` | T2 | M | scaffold | Domain entities, repository interfaces, fakes, images |
| R3 | `App-ui-kit-core` | T2 | M | theme-i18n | Buttons, inputs, selectors, counters, nav, sheet, gallery |
| R4 | `App-ui-kit-composite` | T2 | M | ui-kit-core, data-fakes | Vehicle card, fare summary, timeline, states |
| R4 | `App-explore` | T2 | M | ui-kit-core, data-fakes | Explore, sheets, draft, deep links, language picker |
| R5 | `App-search-results` | T2 | M | explore, ui-kit-composite | Results and states |
| R5 | `App-help-profile` | T2 | M | ui-kit-composite, theme-i18n | Help, Profile, language, local data delete |
| R6 | `App-vehicle-details` | T2 | S | search-results | **Preview A** after this round |
| R6 | `App-my-trips` | T2 | M | ui-kit-composite, data-fakes | List, details, cancel/change (simulated), preview tools |
| R7 | `App-booking-pickup-journey` | T2 | M | vehicle-details | Pickup/drop-off, journey |
| R8 | `App-booking-passenger-checklist` | T2 | M | pickup-journey | Passenger form, checklist |
| R8 | `App-flavors-and-build-config` | T3 | M | scaffold | Android/iOS flavors, per-env config files (added 2026-10-29) |
| R8 | `App-quality-ci` | T2 | M | scaffold | CI, dependency scan, quality gates; needs the git host (added 2026-10-29) |
| R9 | `App-booking-review-confirm` | T2 | M | passenger-checklist | Review, request, Pending/Success |
| R9 | `App-pwa-static-preview` | T3 | M | R5 done | Manifest, service worker, headers, build, preview hosting |
| R10 | `App-static-e2e-qa` | T2 | M | all | End-to-end tests, a11y, km/vi QA, performance, fix list — **Preview B (complete)** |

18 tasks collapse to **10 rounds** with the parallel groups. At the planning estimate of 1.5–2 working days per round that is roughly **3–4 weeks** to Preview B; Preview A (explore → results → details, tabs, language switching) is about 9 working days in.

## Milestones (what the team can look at)
- **Preview A (after R6):** run it in Chrome/phone: explore, search with fake data, vehicle details, help/profile, My Trips (seeded), switch en/km/vi.
- **Preview B (after R10):** the complete booking flow end to end, installable PWA on a preview URL, all statuses via the preview tools.

## Best practices added to the plan (2026-10-29)
- **Flavors** (dev / preview / prod, installable side by side) → `App-flavors-and-build-config`. Web uses the same per-environment config files.
- **CI, dependency updates and vulnerability scanning** → `App-quality-ci`.
- Already in: strict lints, architecture test, secret-scan hook, localisation parity tests, token contract test, goldens.
- Planned inside later tasks: store privacy declarations and Apple privacy manifest, obfuscated release builds with symbol files, crash reporting without personal data (`App-store-release` / `App-integrate-api`), accessibility audit (`App-static-e2e-qa`), performance budget (`App-pwa-static-preview`).
- Deliberately **not** added yet: remote feature flags and a full analytics SDK (no provider chosen; ports exist so they can be added without touching features).

## Quality bar for every task here
Follows the Definition of Done in the architecture doc: analyzer clean, tests green (including the architecture test), runs on Chrome and matches Figma, en/km/vi checked, accessibility checks, docs updated, tier gates passed. The G5 review is by a separate agent; if none is available the task is not moved past `4-testing/` until the owner or the `code-review` skill has reviewed it.

## Out of scope
OTP/accounts, real payments, any network call, analytics providers, push, native store release, backend, admin, landing.
