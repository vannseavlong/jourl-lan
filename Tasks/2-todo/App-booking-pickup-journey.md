# App-booking-pickup-journey — Pickup & drop-off and journey details

- **ID:** T-0003
- **Owner:** owner (agent: Claude)
- **Claimed by:** none
- **Started / updated:** – / 2026-10-29
- **Due:** none
- **Depends on:** `App-vehicle-details`
- **Tier:** T2 · foundation/shared code, new screens or features
- **Size / round:** M / R7 of `Tasks/_plans/App-static-prototype.md`
- **Touches:** customer-app: `lib/features/booking`

## Goal
Build Pickup & Drop-off (Figma `17:2`, error `26:1509`) and Journey Details (`17:86`, round trip `17:192`).

## Docs and design
- Plan: `Tasks/_plans/App-static-prototype.md` · Architecture: `Docs/architecture/06-customer-app-architecture.md` · Requirements: `Docs/requirements/01-customer-app-pwa.md`, `02-business-rules.md` · Tokens: `Docs/architecture/04-frontend.md`
- Figma: https://www.figma.com/design/ctYWBeqyb6VGn0Apr5L0sO (node ids in the doc above and in the checklist)

## Done when
- [ ] Designated points or custom address inside a service zone (zone check from fake data), notes; zone error state with suggestions
- [ ] Journey: time slot, passengers, luggage, special requests; round trip adds return date and slot; totals re-quoted
- [ ] Draft saved at every step; back never loses data; flow guard prevents skipping ahead
- [ ] Tests, goldens en/km, accessibility
- [ ] Definition of Done in doc 06 met (analyzer clean, tests green, runs on Chrome and matches Figma, en/km/vi checked, accessibility, docs updated)

## Gates (T2)
- G1 scope check · G2 static checks (`dart format`, `flutter analyze`) · G3 tests (new logic has tests) · G4 run on Chrome and compare with Figma · G5 code review by a separate agent · G6 security review (input/data touched) · G7 docs sync · G8 commit/PR message · G11 changelog entry

## Notes
Static build: fake data only, no network. Keep View/ViewModel free of data-layer imports so the API can replace the fakes later.
