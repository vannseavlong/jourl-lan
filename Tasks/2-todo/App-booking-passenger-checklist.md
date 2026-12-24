# App-booking-passenger-checklist — Passenger information and cross-border checklist

- **ID:** T-0002
- **Owner:** owner (agent: Claude)
- **Claimed by:** none
- **Started / updated:** – / 2026-10-29
- **Due:** none
- **Depends on:** `App-booking-pickup-journey`
- **Tier:** T2 · foundation/shared code, new screens or features
- **Size / round:** M / R8 of `Tasks/_plans/App-static-prototype.md`
- **Touches:** customer-app: `lib/features/booking`

## Goal
Build Passenger Information (Figma `17:319`, validation `24:835`) and Cross-Border Checklist (`19:219`, `19:296`).

## Docs and design
- Plan: `Tasks/_plans/App-static-prototype.md` · Architecture: `Docs/architecture/06-customer-app-architecture.md` · Requirements: `Docs/requirements/01-customer-app-pwa.md`, `02-business-rules.md` · Tokens: `Docs/architecture/04-frontend.md`
- Figma: https://www.figma.com/design/ctYWBeqyb6VGn0Apr5L0sO (node ids in the doc above and in the checklist)

## Done when
- [ ] Lead passenger name, phone with country code (+855/+84), email; other passengers name-only optional; inline validation from domain validators; correct keyboard types; privacy note
- [ ] Checklist items from fake content (3 languages, version stamp); Continue enabled only when all ticked; acknowledgement stored in the draft with version and time; wording never states rules as fact
- [ ] Tests including invalid and hostile inputs, goldens en/km, accessibility
- [ ] Definition of Done in doc 06 met (analyzer clean, tests green, runs on Chrome and matches Figma, en/km/vi checked, accessibility, docs updated)

## Gates (T2)
- G1 scope check · G2 static checks (`dart format`, `flutter analyze`) · G3 tests (new logic has tests) · G4 run on Chrome and compare with Figma · G5 code review by a separate agent · G6 security review (input/data touched) · G7 docs sync · G8 commit/PR message · G11 changelog entry

## Notes
Static build: fake data only, no network. Keep View/ViewModel free of data-layer imports so the API can replace the fakes later.
