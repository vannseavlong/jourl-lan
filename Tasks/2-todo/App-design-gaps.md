# App-design-gaps — Figma: missing screens and Khmer/Vietnamese checks

- **ID:** T-0005
- **Owner:** owner (agent: Claude)
- **Claimed by:** none
- **Started / updated:** – / 2026-10-29
- **Due:** none
- **Depends on:** none
- **Tier:** T0 · design only, no code
- **Size / round:** M / R1 of `Tasks/_plans/App-static-prototype.md`
- **Touches:** Figma file `ctYWBeqyb6VGn0Apr5L0sO` only

## Goal
Close the design gaps listed in Docs/requirements/01-customer-app-pwa.md so that build tasks have a frame for every state and language.

## Docs and design
- Plan: `Tasks/_plans/App-static-prototype.md` · Architecture: `Docs/architecture/06-customer-app-architecture.md` · Requirements: `Docs/requirements/01-customer-app-pwa.md`, `02-business-rules.md` · Tokens: `Docs/architecture/04-frontend.md`
- Figma: https://www.figma.com/design/ctYWBeqyb6VGn0Apr5L0sO (node ids in the doc above and in the checklist)

## Done when
- [ ] New Figma page for gaps/languages with: language picker (sheet), offline/error/maintenance screen, cancel-booking sheet (with policy and fee), change-request sheet, delete-my-data flow, OTP screens (for later, flagged)
- [ ] Khmer and Vietnamese versions of Explore, Search Results, Vehicle Details, Review and Confirmation using real translated strings (Noto Sans Khmer, taller line height); components fixed where text overflows
- [ ] Pending confirmation copy and badge text updated per the doc (Pending / Awaiting confirmation; "Request booking")
- [ ] Fix the weekday in all frames: 14 Nov 2026 is a Saturday (design says Fri)
- [ ] Frame names and node ids added to the screens table in `Docs/requirements/01-customer-app-pwa.md`
- [ ] Definition of Done in doc 06 met (analyzer clean, tests green, runs on Chrome and matches Figma, en/km/vi checked, accessibility, docs updated)

## Gates (T0)
- G1 scope check · G7 docs sync · G8 commit message

## Notes
Static build: fake data only, no network. Keep View/ViewModel free of data-layer imports so the API can replace the fakes later.
