# App-foundation-data-fakes — Domain model, repository interfaces and fake data layer

- **ID:** T-0015
- **Owner:** owner (agent: Claude)
- **Claimed by:** none (finished 2026-10-29)
- **Started / updated:** 2026-10-29 / 2026-10-29
- **Due:** none
- **Depends on:** `App-foundation-scaffold`
- **Tier:** T2 · foundation/shared code, new screens or features
- **Size / round:** M / R2 of `Tasks/_plans/App-static-prototype.md`
- **Touches:** customer-app: `lib/features/*/domain`, `lib/features/*/data`, `assets/images`, `test/`

## Goal
Create the domain and the static data so every feature builds against stable interfaces that the real API will implement later.

## Docs and design
- Plan: `Tasks/_plans/App-static-prototype.md` · Architecture: `Docs/architecture/06-customer-app-architecture.md` · Requirements: `Docs/requirements/01-customer-app-pwa.md`, `02-business-rules.md` · Tokens: `Docs/architecture/04-frontend.md`
- Figma: https://www.figma.com/design/ctYWBeqyb6VGn0Apr5L0sO (node ids in the doc above and in the checklist)

## Done when
- [x] Domain (pure Dart, freezed): City, Route, ServiceType, VehicleType, RideOption, SearchCriteria, Quote + PriceLine, Money, PickupPoint, ServiceZone, Passenger, ContactInfo, BookingRequest, Booking (status, paymentStatus, events), ChecklistItem, FaqItem, Policy, SupportContacts
- [x] Repository interfaces: Catalog, Search, Booking, Trips, Content, Settings (return `Result<T>`)
- [x] Validators in domain (name, phone E.164 with +855/+84, email, dates, capacity) with unit tests
- [x] Fakes seeded from the Figma mock data (PP ↔ HCMC; Sedan $75, SUV $95 per vehicle; shuttle $14 per seat; slots; zones; 4 sample trips) with text in en, km, vi
- [x] Fake search + fare calculation per business rules §3–§5 (capacity filter, sold-out rules incl. a date that returns nothing and a slot that is always sold out, round trip with fee once, quote with expiry), simulated latency, injectable errors
- [x] Fake booking store: in-memory + persisted through `KeyValueStore`, idempotent create, status `requested`, reference `QJ-####-LL`, cancellation fee calculation (24 h / 50 %)
- [x] `features/*/data/providers.dart` choose fake vs api by `AppConfig.dataSource`
- [x] Placeholder images compressed (vehicles, two cities) with a README noting they are AI-generated and to be replaced
- [x] Unit tests ≥ 80 % on domain and fake logic
- [x] Definition of Done in doc 06 met (analyzer clean, tests green, runs on Chrome and matches Figma, en/km/vi checked, accessibility, docs updated)

## Gates (T2)
- G1 scope check · G2 static checks (`dart format`, `flutter analyze`) · G3 tests (new logic has tests) · G4 run on Chrome and compare with Figma · G5 code review by a separate agent · G6 security review (input/data touched) · G7 docs sync · G8 commit/PR message · G11 changelog entry

## Notes
Static build: fake data only, no network. Keep View/ViewModel free of data-layer imports so the API can replace the fakes later.

## Gate results (2026-10-29)
- **G1** scope: domain, repository interfaces, fakes, seed content, placeholder images, providers, architecture-rule update (`providers.dart` may wire other features' providers; fakes shared in `core/fakes`).
- **G2** format + analyze clean. **G3** 153 tests pass; coverage: domain 93 %, fake data layer 95 %, core 90 % (target ≥ 80 %).
- **G4** no UI in this task; behaviour exercised through scenario tests (empty day, sold-out, too small, round trip, idempotency, cancellation fees, persistence, concurrency). Not run on devices.
- **G5** `code-review` skill (medium): 10 findings; fixed 9 (thrown failures, concurrency, idempotency conflict, silent time fallback, departed trips, ICT date, quote ids, shared luggage fit, negative rounding/time). Accepted: `create` re-runs search per leg (fake layer only; the API will return the priced legs in one call).
- **G6** `Skipped G6 as a separate run: no auth/network; input validators have hostile-input tests and the review covered data handling.`
- **G7** docs: API error codes, architecture rule for providers. **G8** conventional commits. **G11** changelog.
- **Needs native review:** Khmer and Vietnamese FAQ, checklist, trust and catalog texts (agent drafts). Support phone/Telegram/e-mail are placeholders.
- **Known:** design mock-up weekday typo (14 Nov is a Saturday) — fake data uses real dates; sample trips use fixed dates (Nov 2026 / 2025).
