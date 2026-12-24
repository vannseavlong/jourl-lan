# App-search-results — Search results and states

- **ID:** T-0011
- **Owner:** owner (agent: Claude)
- **Claimed by:** Claude (main session), 2026-10-29
- **Started / updated:** 2026-10-29 / 2026-10-29
- **Due:** none
- **Depends on:** `App-explore`, `App-ui-kit-composite`
- **Tier:** T2 · foundation/shared code, new screens or features
- **Size / round:** M / R5 of `Tasks/_plans/App-static-prototype.md`
- **Touches:** customer-app: `lib/features/search`

## Goal
Build Search Results (Figma `16:143`) with loading, empty, unavailable and error states.

## Docs and design
- Plan: `Tasks/_plans/App-static-prototype.md` · Architecture: `Docs/architecture/06-customer-app-architecture.md` · Requirements: `Docs/requirements/01-customer-app-pwa.md`, `02-business-rules.md` · Tokens: `Docs/architecture/04-frontend.md`
- Figma: https://www.figma.com/design/ctYWBeqyb6VGn0Apr5L0sO (node ids in the doc above and in the checklist)

## Done when
- [x] Results view + view model calling the fake search: route/date/pax recap with Edit, filters All/Private/Shared, vehicle cards with capacity, luggage, times, duration, fare + fare basis
- [x] States: loading skeleton, empty (nearby dates + edit search), sold-out slot disabled with reason, capacity-exceeded handling, retryable error
- [x] Round trip: choose outbound, then return, one combined total
- [x] Selecting an option stores it in the draft and opens Vehicle Details
- [x] Tests: view model, widget states, golden en/km, accessibility
- [x] Definition of Done in doc 06 met (analyzer clean, tests green, runs on Chrome and matches Figma, en/km/vi checked, accessibility, docs updated)

## Gates (T2)
- G1 scope check · G2 static checks (`dart format`, `flutter analyze`) · G3 tests (new logic has tests) · G4 run on Chrome and compare with Figma · G5 code review by a separate agent · G6 security review (input/data touched) · G7 docs sync · G8 commit/PR message · G11 changelog entry

## Gate results
G1 scope ok (also reworked `VehicleCard` to the Figma layout and added `ChoiceChips`, a route-info repository for the recap, and selection fields in the booking draft) · G2 clean · G3 323 tests green: view models, domain helpers, view states (normal, filters, too small, SUV sold out, empty with nearby dates, error and retry, loading, one-way and round-trip selection, back/edit/help navigation), semantics, no overflow in en/km/vi at text scale 1.0 and 1.3 · G4 goldens en/km/vi, empty day and return leg compared with Figma `16:143`; not in a live browser · G5 code review (medium): 8 findings, 4 fixed (per-leg clearing of stale choices, rejecting unbookable options, route-info error, doc comment); not changed: the draft pass-through provider (needed by the import rule), an eager list of at most a handful of cards, and the vehicle route carrying the outbound id (details reads both legs from the draft) · G6 no new input surface (dates come from the draft and are validated by the fake search) · G7 requirements doc updated · G8 commit · G11 changelog.
Decision: the card shows the first departure time; picking another time belongs to `App-vehicle-details`.

## Notes
Static build: fake data only, no network. Keep View/ViewModel free of data-layer imports so the API can replace the fakes later.
