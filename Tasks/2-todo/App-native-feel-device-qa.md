# App-native-feel-device-qa — Native-feel QA on real devices

- **ID:** T-0025
- **Owner:** owner (agent: Claude)
- **Claimed by:** none
- **Started / updated:** – / 2026-10-30
- **Due:** none
- **Depends on:** `App-adaptive-controls`, `App-adaptive-navigation`
- **Tier:** T1 · tests and a findings list, small fixes only
- **Size / round:** S / N3 of `Tasks/_plans/App-native-ux.md`
- **Touches:** customer-app: `integration_test/`, `Docs/` checklist; small fixes in the kit files named in the findings

## Goal
Check on real iPhone and Android phones that the app feels native, and fix or list what does not.

## Docs and design
- Architecture: `Docs/architecture/06-customer-app-architecture.md` ("Native UX and platform interop") · Plan: `Tasks/_plans/App-native-ux.md` · Tokens: `Docs/architecture/04-frontend.md`

## Done when
- [ ] Checklist run on one small and one large iPhone and two Android phones (one low-end): swipe-back, scrolling, sheets/dialogs, pickers, keyboard, haptics, safe areas, dynamic type 1.3, reduced motion, Khmer and Vietnamese text
- [ ] Booking flow end to end on each device; PWA on iOS Safari and Android Chrome still shows the Material look
- [ ] Findings list ranked by severity; blocking items fixed in this task, the rest filed as tasks
- [ ] The checklist is saved as a reusable doc and linked from `customer-app/CLAUDE.md`

## Gates (T1)
- G1 scope · G2 static checks · G3 existing tests · G4 run on real devices · G8 commit message · G11 changelog
