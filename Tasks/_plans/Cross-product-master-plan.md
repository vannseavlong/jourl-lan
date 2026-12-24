# Master plan — KOCHAR (all surfaces)

Status: v2.1 · 2026-10-29 · written with the `task-planner` skill, updated with the owner's answers.

**Re-sequenced (2026-10-29): the static customer app + PWA is built first** so the team can review the real UI before backend and infra start. That track is planned in `App-static-prototype.md` (16 tasks, in `Tasks/2-todo/`) and **replaces the App rows and the App parts of rounds R1–R17 below** for the static phase. After Preview B the backend rounds start, and the app gains `App-integrate-api` tasks (generated client, OTP, token storage) that swap the fakes for the API. Everything else in this plan (backend, admin, landing, launch) stays as written.

## Goal
Launch phase 1: real cross-border bookings (Phnom Penh ↔ Ho Chi Minh City) through the customer PWA (app stores right after), run by operations in the admin portal on one backend, with a landing site that also recruits drivers. All in **English, Khmer and Vietnamese**. Scope and reasons: `Docs/requirements/` (start at `00-product-overview.md`, `07-roadmap-phases.md`).

## Decisions already made
| # | Decision | Source |
|---|---|---|
| 1 | The project is brand new; `backend-api` is **ours** and writable. `AGENTS.md` was rewritten accordingly (no read-only backend, no backend-request/response docs) | Owner, 2026-10-29 |
| 2 | Task prefixes: `Web`, `App`, `API`, plus `Cross` for multi-repo work. `AGENTS.md` and `Tasks/README.md` updated | Owner |
| 3 | **Three languages at launch (en, km, vi)**, multi-language structure from day one on every surface | Owner |
| 4 | **Prices and driver rates are editable by the team and change over time** → versioned, effective-dated fare data with preview and change log (`Docs/requirements/02-business-rules.md` §3a) | Owner |
| 5 | **Team = the owner + AI agents.** Plan is sized for that (see Capacity) | Owner |
| 6 | Phase 1 payment = request + manual payment (no card gateway); Pending is the default confirmation | Planner, from the goal "real bookings first" |
| 7 | Guest booking; phone/email OTP only for My Trips | Planner |
| 8 | One modular-monolith backend, route groups `public` / `user` / `admin` / `driver` (driver empty in phase 1); contract-first OpenAPI in `Docs/api/` | Planner |
| 9 | PWA first, native store releases after the pilot; same Flutter code | Planner |
| 10 | Admin and driver portal are one React app (driver role in phase 2) | Planner |

## Flow (all new — nothing exists in code yet)
1. Visitor lands on the **landing site** (SEO) → opens the **PWA** with a prefilled route.
2. Traveller searches, picks a vehicle, enters pickup/passenger info, acknowledges the border checklist, **requests** the booking (guest). *API: search → quote → create booking.*
3. System holds capacity, emails the customer, alerts ops (Telegram + admin inbox).
4. Ops confirms in **admin**: assigns a driver, sends the driver brief by chat/phone, confirms → customer gets the e-ticket.
5. Customer sees status in My Trips (OTP), can cancel/request changes under the policy.
6. Trip happens; ops marks completed, records payment and driver cost.
7. Driver prospects apply on the landing site → admin review → driver record.
Failure paths: no capacity, price changed, outside zone, request unconfirmed (expiry), cancellation fees, border delays (manual).

## Screens and states
Customer: 12 screens + states in Figma (`Docs/requirements/01-customer-app-pwa.md`). **Designs still missing:** admin portal, landing site, OTP / offline / error screens, cancel and change-request sheets, language picker, account deletion, and **Khmer and Vietnamese checks of every customer screen**.

## Data and API
`Docs/architecture/03-data-model.md`, `Docs/requirements/02-business-rules.md`, `Docs/api/00-api-overview.md` (OpenAPI file produced by `API-contract-p1`), stack in `Docs/architecture/01-tech-stack.md`.

## Capacity (how this plan is sized)
- **One human (the owner) + AI agents.** Agents build; the owner decides, supplies business data, reviews and merges.
- **At most 3 agents in parallel**, each on its own task, worktree and branch. More than 3 makes the owner's review the bottleneck, not the building.
- **A "round" = up to 3 tasks built in parallel, then reviewed and merged.** Planning assumption: **about 1.5–2 working days per round** (agent build + gates + owner review). **17 rounds ≈ 5.5–7 weeks** of calendar time to a pilot-ready build. This is an estimate to calibrate after rounds 1–3; content approval, translation review, accounts and legal run alongside and can delay the pilot even if the build is on time.
- **Owner review load:** about 50 PRs (53 tasks, 3 of them Pilot+, a few are Figma-only). To keep that workable, each task ends with a **review pack** (what changed, how it was tested, demo/screens, risks, what was not tested) and a **separate review agent** runs G5/G6 for T2/T3. The owner reads the pack and checks the demo; line-by-line review is reserved for auth, money and migrations (see open question 1).
- **Merge order within a round:** shared registration files (module lists, router, theme) are merged one task at a time to avoid conflicts.

## Task breakdown
Sizes: S ≤ 1 day · M 1–2 days (bigger work is already split). Tier by `Tasks/PIPELINE.md` (highest signal; re-checked before testing). "Pilot" = needed before the first real bookings; "Pilot+" = right after, before paid marketing. Design tasks produce Figma frames (T0, done by agents with the Figma tools).

### Rounds (each round: the tasks run in parallel)
| Round | Tasks (3 lanes) | Why together |
|---|---|---|
| R1 | `API-contract-p1` · `API-foundation` · `App-design-gaps` | Contract and scaffold unblock everyone; design gaps (incl. km/vi) are independent |
| R2 | `App-foundation` · `Web-admin-foundation` · `API-data-model` | Scaffolds use the contract; schema starts |
| R3 | `API-auth` · `API-pricing-quotes` · `App-ui-kit` | Separate modules |
| R4 | `API-catalog-search` · `API-content` · `App-explore` | |
| R5 | `API-booking-create` · `Web-design-admin` · `App-search-results` | Booking core; admin design needed by R7 |
| R6 | `API-notifications` · `API-admin-bookings` · `App-vehicle-details` | |
| R7 | `Web-admin-bookings-inbox` · `App-booking-pickup-journey` · `API-infra-environments` | Staging environment appears |
| R8 | `Web-admin-bookings-actions` · `App-booking-passenger-checklist` · `API-booking-manage` | |
| R9 | `App-booking-review-confirm` · `API-admin-catalog` · `API-admin-users-reporting` | **Milestone M1** |
| R10 | `App-auth-otp` · `Web-admin-catalog` · `API-admin-drivers` | |
| R11 | `App-my-trips` · `Web-admin-fares-availability` · `Web-admin-auth-users` | |
| R12 | `App-help-profile` · `Web-admin-content` · `API-driver-intake` | |
| R13 | `Web-admin-drivers` · `Web-design-landing` · `Web-admin-settings` | **Milestone M2** |
| R14 | `Web-landing-foundation` · `Web-landing-pages` · `Cross-translations-ui` | |
| R15 | `Web-landing-routes-seo` · `Web-landing-driver-form` · `Cross-translations-content` | **Milestone M3** |
| R16 | `App-pwa-release` · `Cross-e2e-booking-path` · `Cross-ops-runbook` | |
| R17 | `Cross-security-review` · `Cross-pilot-readiness` (+ fixes) | **Milestone M4: pilot** |
| After | `App-store-release` · `Web-admin-customers` · `Web-admin-finance-marketing-lite` | **Pilot+** |

### Milestones (each ends with something you can see)
- **M1 — Walking skeleton (after R9, on staging):** pick a route in the PWA, see priced options, submit a request; it appears in the admin inbox; ops confirms; the customer gets an email. Proves the whole chain early, in English.
- **M2 — Full journey and ops tooling (after R13):** complete customer flow (OTP, My Trips, cancel, Help, Profile), admin catalog/fares (versioned, preview), content, drivers and applications, settings, users/roles/2FA.
- **M3 — Front door and languages (after R15):** landing site in 3 languages, driver application → admin review, Khmer and Vietnamese UI and content in place.
- **M4 — Pilot-ready (after R17):** end-to-end tests, security review, restore drill, staff trained, real data seeded, go/no-go.

### Task list (details; depends on = must be merged first)
**Design and contract**
| Task | Repo | Depends on | Tier · size | Phase | Scope |
|---|---|---|---|---|---|
| `API-contract-p1` | `Docs/api` | – | T3 · M | Pilot | OpenAPI 3.1 for public/user/admin phase 1, error model, mock-server config |
| `App-design-gaps` | Figma | – | T0 · M | Pilot | OTP, offline/error, cancel sheet, change-request sheet, language picker, delete account, Pending copy; **Khmer + Vietnamese check of all 12 screens** (fonts, expansion) |
| `Web-design-admin` | Figma | – | T0 · M | Pilot | IA, nav, request inbox, booking detail, catalog and **fare-version editor with preview**, content editor, dashboard |
| `Web-design-landing` | Figma | – | T0 · M | Pilot | Home, route page, how it works, driver form, contact, language switcher |

**Backend (`backend-api`)**
| Task | Depends on | Tier · size | Phase | Scope |
|---|---|---|---|---|
| `API-foundation` | – | T2 · M | Pilot | Scaffold, config, Docker/compose Postgres, CI, logging, errors, OpenAPI serving, route groups with separate guards, health, i18n plumbing |
| `API-infra-environments` | `API-foundation` | T3 · M | Pilot | Staging + production, domains, secrets, CI/CD, backups, Sentry, uptime checks |
| `API-data-model` | `API-foundation` | T3 · M | Pilot | Schema, migrations, versioned fares + driver rates, pilot seed |
| `API-auth` | `API-foundation` | T3 · M | Pilot | Admin login + RBAC + TOTP, customer OTP + booking-scoped token, driver guard stub, rate limits |
| `API-pricing-quotes` | `API-data-model` | T3 · M | Pilot | Fare lookup by effective date, fees, round trip, quotes with expiry, price snapshot, unit tests |
| `API-catalog-search` | `API-data-model` | T2 · M | Pilot | Catalog, zones, locations, search with availability (multi-language fields) |
| `API-content` | `API-data-model` | T2 · S | Pilot | Public content endpoints + admin CRUD with versions and translations |
| `API-booking-create` | `API-pricing-quotes`, `API-catalog-search`, `API-auth` | T3 · M | Pilot | Create booking, holds, reference, idempotency, events, checklist ack, ops-created bookings |
| `API-notifications` | `API-foundation` | T2 · M | Pilot | Outbox, email templates (3 languages), Telegram ops alert, reminders, failure alerts |
| `API-admin-bookings` | `API-booking-create`, `API-auth` | T3 · M | Pilot | Inbox/list/filter, confirm/decline/cancel/edit, assignment, driver brief, payments ledger, exports |
| `API-booking-manage` | `API-booking-create` | T3 · M | Pilot | Lookup, cancel (policy), change requests, expiry job, my trips, account deletion |
| `API-admin-catalog` | `API-pricing-quotes` | T3 · M | Pilot | Catalog CRUD, **fare/driver-rate versioning, preview, change log**, availability, policies |
| `API-admin-users-reporting` | `API-auth` | T3 · M | Pilot | Staff/roles/audit log, dashboard summary, settings, source report |
| `API-admin-drivers` | `API-data-model`, `API-auth` | T3 · M | Pilot | Drivers, vehicles, documents, driver cost, applications review |
| `API-driver-intake` | `API-data-model` | T3 · M | Pilot | Public driver application, signed uploads, anti-spam |

**Customer app + PWA (`customer-app`)** — feature tasks share router/theme/booking draft, so they stay in sequence.
| Task | Depends on | Tier · size | Phase | Scope |
|---|---|---|---|---|
| `App-foundation` | `API-contract-p1` | T2 · M | Pilot | Flutter (mobile + web), tokens → theme, router, **i18n with en/km/vi + Khmer font**, generated client, PWA shell, CI |
| `App-ui-kit` | `App-foundation` | T2 · M | Pilot | Component library + goldens (also checked in km/vi) |
| `App-explore` | `App-ui-kit` | T2 · M | Pilot | Explore, city/date/passenger sheets, round-trip, swap, popular routes, language picker |
| `App-search-results` | `App-explore` | T2 · M | Pilot | Results, filters, loading/empty/unavailable, round-trip selection |
| `App-vehicle-details` | `App-search-results` | T2 · S | Pilot | Details, quote breakdown, confirmed vs illustrative |
| `App-booking-pickup-journey` | `App-vehicle-details` | T2 · M | Pilot | Pickup/drop-off (zones, errors), journey details, draft persistence |
| `App-booking-passenger-checklist` | `App-booking-pickup-journey`, `API-content` | T2 · M | Pilot | Passenger form + validation, checklist + acknowledgement |
| `App-booking-review-confirm` | `App-booking-passenger-checklist`, `API-booking-create` | T2 · M | Pilot | Review, request booking, Pending/Success confirmation, error handling |
| `App-auth-otp` | `API-auth`, `App-design-gaps` | T3 · M | Pilot | OTP flows, token storage, session |
| `App-my-trips` | `App-auth-otp`, `API-booking-manage` | T2 · M | Pilot | My Trips, empty state, trip details, cancel, change request |
| `App-help-profile` | `App-auth-otp`, `API-content` | T2 · M | Pilot | Help, FAQ, contact, profile, language, delete account |
| `App-pwa-release` | all App tasks above | T3 · M | Pilot | Manifest, service worker, update prompt, hosting/CDN, perf budget, analytics, domain |
| `App-store-release` | `App-pwa-release` | T3 · M | Pilot+ | Signing, store listings/privacy, builds, review |

**Admin portal (`admin-web`)**
| Task | Depends on | Tier · size | Phase | Scope |
|---|---|---|---|---|
| `Web-admin-foundation` | `API-contract-p1` | T2 · M | Pilot | React scaffold, tokens, layout/nav, auth shell, generated client, data table + form kit, CI |
| `Web-admin-bookings-inbox` | `Web-admin-foundation`, `API-admin-bookings`, `Web-design-admin` | T2 · M | Pilot | Dashboard (basic), request inbox, list/filter, detail + timeline |
| `Web-admin-bookings-actions` | `Web-admin-bookings-inbox` | T3 · M | Pilot | Confirm/decline/cancel, create booking for customer, assign driver, driver brief, payments, resend e-ticket |
| `Web-admin-catalog` | `API-admin-catalog`, `Web-design-admin` | T3 · M | Pilot | Cities, locations, zones, routes, vehicle types, slots |
| `Web-admin-fares-availability` | `Web-admin-catalog` | T3 · M | Pilot | **Fare and driver-rate editor with versions, effective dates, preview, change log**, fees, availability/blackouts, policy editor |
| `Web-admin-content` | `API-content` | T2 · M | Pilot | CMS editors, versions, **per-language translations with missing-translation flags**, preview, templates |
| `Web-admin-drivers` | `API-admin-drivers` | T3 · M | Pilot | Drivers/vehicles, documents, applications queue |
| `Web-admin-auth-users` | `Web-admin-foundation`, `API-auth`, `API-admin-users-reporting` | T3 · M | Pilot | Login, 2FA, staff, roles, audit viewer |
| `Web-admin-settings` | `API-admin-users-reporting` | T2 · S | Pilot | Contacts, SLA, hold time, ops chat id |
| `Web-admin-customers` | `API-admin-users-reporting` | T2 · S | Pilot+ | Customer list and detail |
| `Web-admin-finance-marketing-lite` | `Web-admin-bookings-actions` | T3 · M | Pilot+ | Revenue/cost and margin report, source/funnel report, exports |

**Landing site (`landing-web`)**
| Task | Depends on | Tier · size | Phase | Scope |
|---|---|---|---|---|
| `Web-landing-foundation` | – | T1 · S | Pilot | Next.js scaffold, tokens, **/en /km /vi routing + Khmer font**, SEO baseline, CI |
| `Web-landing-pages` | `Web-landing-foundation`, `Web-design-landing`, `API-content` | T1 · M | Pilot | Home, how it works, vehicles, trust, FAQ, about, legal, contact |
| `Web-landing-routes-seo` | `Web-landing-pages` | T1 · M | Pilot | Route pages (first route, both directions), structured data, sitemap, hreflang, hand-off links with UTM |
| `Web-landing-driver-form` | `API-driver-intake`, `Web-design-landing` | T2 · M | Pilot | Driver application form, uploads, validation, bot challenge, states |

**Cross-cutting and launch**
| Task | Depends on | Tier · size | Phase | Scope |
|---|---|---|---|---|
| `Cross-translations-ui` | `App-help-profile` | T0 · M | Pilot | Khmer and Vietnamese UI strings for app and landing (agent draft → native review by named reviewers) |
| `Cross-translations-content` | `Web-admin-content`, `API-content` | T0 · M | Pilot | FAQ, checklist, policies, email templates, route pages in km/vi (draft → native review; legal text reviewed by a person) |
| `Cross-e2e-booking-path` | `App-booking-review-confirm`, `Web-admin-bookings-actions` | T3 · M | Pilot | Automated end-to-end: search → request → admin confirm → e-ticket → cancel, in all 3 languages |
| `Cross-ops-runbook` | `Web-admin-bookings-actions` | T0 · S | Pilot | Final runbook with real screens |
| `Cross-security-review` | Waves above | T3 · M | Pilot | Auth/role tests, upload and PII checks, headers, dependency scan, fix list |
| `Cross-pilot-readiness` | everything above | T3 · M | Pilot | Seed real data, staff training, monitoring + alert drill, restore drill, legal text in place, go/no-go |

53 tasks: 50 for the pilot (17 rounds), 3 Pilot+.

## Your tasks (only you can do these) and when they are needed
| When | What |
|---|---|
| Before R1 | Choose name and domain; create the git host org and the four repos (CI needs a remote) |
| Before R2 | Answer or accept defaults in `Docs/requirements/08-business-inputs.md` section A |
| Before R3 | Choose the SMS/OTP provider (KYC can take days) and the email-sending provider (add DNS records to the domain) |
| Before R7 | Cloudflare and cloud accounts for staging; Sentry; analytics workspace; Telegram bot (BotFather) and an ops group |
| Before R9 | Real catalog data for the first route (section B): vehicle types, fares, slots, pickup points, zones, policies |
| Before R10 | Start Apple Developer and Google Play accounts (lead time); open the payment accounts you will use manually |
| By R13 | Name the **native Khmer and Vietnamese reviewers** |
| By R14–R15 | Approve drafted content (FAQ, checklist, route pages); legal reviews terms/privacy/cancellation and border wording; licensed photography |
| Before R17 | Line up drivers and vehicles for the first route, ops hours and who answers the phone |

## Levers if the schedule slips (in this order)
1. Keep native store releases and the Pilot+ items after launch (already the plan).
2. **Launch with private rides only.** Shared shuttles stay in the design and data model but are hidden by a flag; this removes seat inventory and shared-departure rules from the first release.
3. Launch with one route direction fully polished and the second a day later (same data, different content).
4. Move translation of long content (route pages) after launch while UI strings stay in all three languages.

## Gaps and risks
- **Khmer text** needs a Khmer font and more line height; the current Figma uses Inter only. Fixed in `App-design-gaps`.
- **Owner review is the bottleneck**, not coding. Round size is capped at 3 on purpose.
- **Content and legal lead times** (translation review, terms, licences/insurance of partner drivers) are outside the build and can delay the pilot.
- **SMS OTP delivery** in Cambodia/Vietnam may be unreliable → email OTP fallback is in `API-auth`.
- **Flutter Web performance** on low-end phones → measured in `App-foundation` and `App-pwa-release`.

## Open questions (planning does not wait; recommendations given)
| # | Question | Recommendation |
|---|---|---|
| 1 | `Tasks/PIPELINE.md` requires human review (G9) on every T3 task. About 24 tasks are T3. Accept "review pack + demo" as G9 for T3 tasks, with line-by-line review only for auth, money (pricing/payments) and migrations? | Yes. A separate review agent still runs G5/G6, so the gate stays honest and the load stays workable |
| 2 | Hosting provider | Cloudflare + one managed Singapore-region cloud |
| 3 | Hold time, minimum notice, confirmation SLA | 12 h, 12 h, 2 h in staffed hours |
| 4 | Cancellation policy | Free to 24 h; 50 % inside; no-show 100 % |
| 5 | Who are the native Khmer and Vietnamese reviewers? | Name them by R13 |
| 6 | Private rides only at launch (lever 2)? | Decide at R5; default is to build both |

All business values and answers are recorded in `Docs/requirements/08-business-inputs.md`.

## Out of scope for phase 1
Driver portal, online payments, promo codes, driver payouts, SMS/WhatsApp/push to customers, saved passengers, live tracking, ratings/feedback, ticketing, dynamic pricing, more than the first route set, marketing automation. See `Tasks/1-backlog/Phase-2-3-backlog.md`.
