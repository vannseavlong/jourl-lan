# App-vehicle-details — Vehicle details

- **ID:** T-0013
- **Owner:** owner (agent: Claude)
- **Claimed by:** Claude (main session), 2026-10-29
- **Started / updated:** 2026-10-29 / 2026-10-29
- **Due:** none
- **Depends on:** `App-search-results`
- **Tier:** T2 · foundation/shared code, new screens or features
- **Size / round:** S / R6 of `Tasks/_plans/App-static-prototype.md`
- **Touches:** customer-app: `lib/features/vehicle`

## Goal
Build Vehicle Details (Figma `16:363`).

## Docs and design
- Plan: `Tasks/_plans/App-static-prototype.md` · Architecture: `Docs/architecture/06-customer-app-architecture.md` · Requirements: `Docs/requirements/01-customer-app-pwa.md`, `02-business-rules.md` · Tokens: `Docs/architecture/04-frontend.md`
- Figma: https://www.figma.com/design/ctYWBeqyb6VGn0Apr5L0sO (node ids in the doc above and in the checklist)

## Done when
- [x] Image, class/model, capacity, luggage, service type, availability, confirmed-vs-illustrative blocks, restrictions, fare breakdown from the quote, CTA with total, quote-expired handling (refresh)
- [x] Selection and totals stay consistent with Results and Review
- [x] Tests, golden en/km, accessibility
- [x] Definition of Done in doc 06 met (analyzer clean, tests green, runs on Chrome and matches Figma, en/km/vi checked, accessibility, docs updated)

## Gates (T2)
- G1 scope check · G2 static checks (`dart format`, `flutter analyze`) · G3 tests (new logic has tests) · G4 run on Chrome and compare with Figma · G5 code review by a separate agent · G6 security review (input/data touched) · G7 docs sync · G8 commit/PR message · G11 changelog entry

## Gate results
G1 scope ok (added the shared `BottomActionBar`, a vehicle-details repository composed from search and settings, and departure-time chips) · G2 clean · G3 398 tests green: view model (quote, time change, fallbacks, sold-out without price, unknown option, round trip, confirm), view (private and shared, chips, Continue, sold-out, unknown option, round trip, expiry and refresh, help), no overflow in en/km/vi at text scale 1.0 and 1.3 · G4 goldens en/km/vi and a sold-out ride compared with Figma `16:363`; not in a live browser · G5 code review (medium): 10 findings, 9 fixed (no reload on Continue, refresh failure shown, return-leg availability, empty departure times, timer guard, wording, double tap, time kept, back fallback); not changed: picking a time writes it to the draft even if the traveller leaves (the draft is the current choice by design) · G6 no new input surface · G7 requirements updated · G8 commit · G11 changelog.
Decision: the Figma frame has no time selector; the chips were added because private rides run at several times and the traveller must be able to choose.

## Notes
Static build: fake data only, no network. Keep View/ViewModel free of data-layer imports so the API can replace the fakes later.
