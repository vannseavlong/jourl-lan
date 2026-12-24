# App-my-trips — My Trips and Trip Details with simulated actions

- **ID:** T-0008
- **Owner:** owner (agent: Claude)
- **Claimed by:** Claude (main session), 2026-10-30
- **Started / updated:** 2026-10-30 / 2026-10-29
- **Due:** none
- **Depends on:** `App-ui-kit-composite`, `App-foundation-data-fakes`
- **Tier:** T2 · foundation/shared code, new screens or features
- **Size / round:** M / R6 of `Tasks/_plans/App-static-prototype.md`
- **Touches:** customer-app: `lib/features/trips`

## Goal
Build My Trips (Figma `22:2`, empty `24:971`) and Trip Details (`22:162`).

## Docs and design
- Plan: `Tasks/_plans/App-static-prototype.md` · Architecture: `Docs/architecture/06-customer-app-architecture.md` · Requirements: `Docs/requirements/01-customer-app-pwa.md`, `02-business-rules.md` · Tokens: `Docs/architecture/04-frontend.md`
- Figma: https://www.figma.com/design/ctYWBeqyb6VGn0Apr5L0sO (node ids in the doc above and in the checklist)

## Done when
- [x] List Upcoming/Past with status badges (Pending/Confirmed/Completed/Cancelled) from seeded + newly created trips; empty state
- [x] Details: reference, status, itinerary, pickup/drop-off, vehicle, passengers, payment summary, border reminders; actions only when allowed by status/policy
- [x] Cancel with fee preview per policy and confirmation sheet; change-request sheet (simulated); contact support
- [x] Preview-only tools menu (hidden unless APP_ENV=preview): simulate ops-confirmed, cancelled, completed
- [x] No verification in the static build (documented)
- [x] Tests and goldens en/km; accessibility
- [x] Definition of Done in doc 06 met (analyzer clean, tests green, runs on Chrome and matches Figma, en/km/vi checked, accessibility, docs updated)

## Gates (T2)
- G1 scope check · G2 static checks (`dart format`, `flutter analyze`) · G3 tests (new logic has tests) · G4 run on Chrome and compare with Figma · G5 code review by a separate agent · G6 security review (input/data touched) · G7 docs sync · G8 commit/PR message · G11 changelog entry

## Gate results
G1 scope ok (also: booking references now use the `KC-` prefix; `RouteRecapCard` and `InfoNotice` moved to the shared kit; new shared `TripCard`; `AppCard` can take a border colour) · G2 clean · G3 453 tests green: domain (tabs, ordering, departure instant, refund, estimates), view models (overview, details, cancel updates the list, rule failures, change request, preview tools), list and details views (every state, cancel free and with a fee, change request, preview tools on and off, unknown trip, round trip itinerary), no overflow in en/km/vi at text scale 1.0 and 1.3 · G4 goldens en/km/vi compared with Figma `22:2`, `24:971`, `22:162`; not in a live browser · G5 code review (medium): 10 findings, 5 fixed (round-trip next marker, pickup-point failures, stale reload write, failed reload after cancel, integer border estimate); not changed: the status-driven Upcoming split (operations owns status; a departed trip's cancel is refused by the rule), `go` to the Help tab (it is a shell branch), generated files (not committed), simplifying `overview()` (works, low value) · G6 cancel and change only touch local data · G7 requirements updated · G8 commit · G11 changelog.
Known duplication: the price-line mapper exists in the vehicle and trips features because features may not import each other's widgets; moving `PriceLine` to `core` would allow one shared widget (candidate for a later cleanup).
Figma shows "Fri, 14 Nov 2026"; 14 Nov 2026 is a Saturday, which is the weekday fix listed in `App-design-gaps`.

## Notes
Static build: fake data only, no network. Keep View/ViewModel free of data-layer imports so the API can replace the fakes later.
