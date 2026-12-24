# App-booking-review-confirm — Review, request booking and confirmation

- **ID:** T-0004
- **Owner:** owner (agent: Claude)
- **Claimed by:** none
- **Started / updated:** – / 2026-10-29
- **Due:** none
- **Depends on:** `App-booking-passenger-checklist`
- **Tier:** T2 · foundation/shared code, new screens or features
- **Size / round:** M / R9 of `Tasks/_plans/App-static-prototype.md`
- **Touches:** customer-app: `lib/features/booking`

## Goal
Build Review (Figma `19:366`), Request received/Pending (`19:632`) and Success (`19:558`) variants.

## Docs and design
- Plan: `Tasks/_plans/App-static-prototype.md` · Architecture: `Docs/architecture/06-customer-app-architecture.md` · Requirements: `Docs/requirements/01-customer-app-pwa.md`, `02-business-rules.md` · Tokens: `Docs/architecture/04-frontend.md`
- Figma: https://www.figma.com/design/ctYWBeqyb6VGn0Apr5L0sO (node ids in the doc above and in the checklist)

## Done when
- [ ] Review: itinerary, passengers, pickup/drop-off, fare summary, policy, payment **preference** (no card); primary button "Request booking"
- [ ] Submit to the fake BookingRepository with an idempotency key and double-tap lock; handle price-changed, no-capacity and generic errors with translated messages
- [ ] Confirmation: Pending panel by default with reference and SLA text; Success variant when status becomes confirmed (via preview tools); View My Trips / Contact support; draft cleared
- [ ] Tests including double submit and error paths, goldens en/km, accessibility
- [ ] Definition of Done in doc 06 met (analyzer clean, tests green, runs on Chrome and matches Figma, en/km/vi checked, accessibility, docs updated)

## Gates (T2)
- G1 scope check · G2 static checks (`dart format`, `flutter analyze`) · G3 tests (new logic has tests) · G4 run on Chrome and compare with Figma · G5 code review by a separate agent · G6 security review (input/data touched) · G7 docs sync · G8 commit/PR message · G11 changelog entry

## Notes
Static build: fake data only, no network. Keep View/ViewModel free of data-layer imports so the API can replace the fakes later.
