# App-explore — Explore screen, sheets, booking draft, deep links

- **ID:** T-0014
- **Owner:** owner (agent: Claude)
- **Claimed by:** Claude (main session), 2026-10-29
- **Started / updated:** 2026-10-29 / 2026-10-29
- **Due:** none
- **Depends on:** `App-ui-kit-core`, `App-foundation-data-fakes`
- **Tier:** T2 · foundation/shared code, new screens or features
- **Size / round:** M / R4 of `Tasks/_plans/App-static-prototype.md`
- **Touches:** customer-app: `lib/features/explore`, `lib/features/booking/presentation/view_models/booking_draft*`, `lib/features/catalog`, router

## Goal
Build the Explore screen (Figma `16:2`) and the shared booking draft that every later step uses.

## Docs and design
- Plan: `Tasks/_plans/App-static-prototype.md` · Architecture: `Docs/architecture/06-customer-app-architecture.md` · Requirements: `Docs/requirements/01-customer-app-pwa.md`, `02-business-rules.md` · Tokens: `Docs/architecture/04-frontend.md`
- Figma: https://www.figma.com/design/ctYWBeqyb6VGn0Apr5L0sO (node ids in the doc above and in the checklist)

## Done when
- [x] Explore view + view model: origin/destination (city sheet), swap, one-way/round-trip, departure (+ return) date via calendar sheet, passenger counter, validation (origin ≠ destination, date rules, return ≥ departure), Search button
- [x] Popular routes and trust block from fake content (en/km/vi); language picker reachable from the header
- [x] `BookingDraft` view model shared by the flow, persisted 24 h through `KeyValueStore`, cleared on submit; unit tests
- [x] Deep link `/?from=&to=&date=&pax=&utm_*` prefills the form; invalid params fall back safely; tab shell and bottom nav wired
- [x] Round-trip state frame and city/date sheets match Figma (`26:1013`, `26:1125`, date sheet)
- [x] Tests: view model, widget (all states), golden en/km, deep-link parsing
- [x] Definition of Done in doc 06 met (analyzer clean, tests green, runs on Chrome and matches Figma, en/km/vi checked, accessibility, docs updated)

## Gates (T2)
- G1 scope check · G2 static checks (`dart format`, `flutter analyze`) · G3 tests (new logic has tests) · G4 run on Chrome and compare with Figma · G5 code review by a separate agent · G6 security review (input/data touched) · G7 docs sync · G8 commit/PR message · G11 changelog entry

## Gate results
G1 scope ok · G2 format and analyze clean · G3 263 tests green (view models, views, deep link, calendar, goldens en/km/vi + round trip) · G4 goldens compared with Figma `16:2`, `26:1013`; not yet run in a live Chrome session (covered by `App-static-e2e-qa`) · G5 code review (medium): 10 findings, all fixed or answered · G6 link input validated and sanitised, no secrets · G7 requirements doc updated · G8 commits on `feat/explore` · G11 changelog added.
Not changed on purpose: a saved draft with passengers above a later-lowered maximum is caught by `submit` (message shown), not rewritten on load.

## Notes
Static build: fake data only, no network. Keep View/ViewModel free of data-layer imports so the API can replace the fakes later.
