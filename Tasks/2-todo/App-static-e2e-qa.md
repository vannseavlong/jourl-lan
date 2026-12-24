# App-static-e2e-qa — End-to-end tests, accessibility, language QA, performance

- **ID:** T-0012
- **Owner:** owner (agent: Claude)
- **Claimed by:** none
- **Started / updated:** – / 2026-10-29
- **Due:** none
- **Depends on:** `App-booking-review-confirm`, `App-pwa-static-preview`
- **Tier:** T2 · foundation/shared code, new screens or features
- **Size / round:** M / R10 of `Tasks/_plans/App-static-prototype.md`
- **Touches:** customer-app: `integration_test/`, docs

## Goal
Prove the static product works end to end and hand over a clean baseline for the backend integration.

## Docs and design
- Plan: `Tasks/_plans/App-static-prototype.md` · Architecture: `Docs/architecture/06-customer-app-architecture.md` · Requirements: `Docs/requirements/01-customer-app-pwa.md`, `02-business-rules.md` · Tokens: `Docs/architecture/04-frontend.md`
- Figma: https://www.figma.com/design/ctYWBeqyb6VGn0Apr5L0sO (node ids in the doc above and in the checklist)

## Done when
- [ ] Integration tests: full booking path (one-way and round trip), tab navigation, language switch, refresh and deep link, cancel flow, sold-out/empty/error states
- [ ] Accessibility pass (semantics, targets, contrast, text scale 1.3, keyboard on web) with fixes
- [ ] Khmer and Vietnamese QA screenshots of every screen reviewed for overflow/clipping; fixes; list of strings needing native review
- [ ] Performance check on Chrome and a mid-range Android profile; results recorded
- [ ] Architecture and dependency audit; docs (06, 01) updated; known-issues list; handover notes for the API integration task
- [ ] Definition of Done in doc 06 met (analyzer clean, tests green, runs on Chrome and matches Figma, en/km/vi checked, accessibility, docs updated)

## Gates (T2)
- G1 scope check · G2 static checks (`dart format`, `flutter analyze`) · G3 tests (new logic has tests) · G4 run on Chrome and compare with Figma · G5 code review by a separate agent · G6 security review (input/data touched) · G7 docs sync · G8 commit/PR message · G11 changelog entry

## Notes
Static build: fake data only, no network. Keep View/ViewModel free of data-layer imports so the API can replace the fakes later.
