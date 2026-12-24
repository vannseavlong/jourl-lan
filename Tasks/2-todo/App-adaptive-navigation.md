# App-adaptive-navigation — Adaptive navigation and date/time pickers

- **ID:** T-0023
- **Owner:** owner (agent: Claude)
- **Claimed by:** none
- **Started / updated:** – / 2026-10-30
- **Due:** none
- **Depends on:** `App-platform-style`
- **Tier:** T2 · edits shared UI-kit components
- **Size / round:** M / N2 of `Tasks/_plans/App-native-ux.md`
- **Touches:** customer-app: `lib/shared/ui_kit/top_bar/`, `bottom_nav/`, `calendar/`, `date_selector/`, `settings_list/`, `gallery/`, their tests and goldens, `lib/app/router/` shell visuals only

## Goal
Top bars, tab bar, lists and date pickers follow each platform's conventions without changing routes or the booking flow.

## Docs and design
- Architecture: `Docs/architecture/06-customer-app-architecture.md` ("Native UX and platform interop") · Plan: `Tasks/_plans/App-native-ux.md` · Tokens: `Docs/architecture/04-frontend.md`

## Done when
- [ ] `AppTopBar`: iOS back chevron with label behaviour and centred title, Android/web Material app-bar behaviour; back always works (swipe-back on iOS, system back on Android, browser back on web)
- [ ] `AppBottomNav`: iOS tab-bar look and Android navigation-bar look from the same `StatefulShellRoute`; tab state is kept per tab as today
- [ ] Date selection: decide and document how range selection works per platform (Cupertino wheel for single date/time where it fits, keep the Material range calendar where the wheel cannot do ranges); weekday/Khmer/Vietnamese formatting still through `core/format`
- [ ] Settings list rows, separators and press feedback per platform
- [ ] Safe areas, notches, home indicator and keyboard avoidance verified on both platforms
- [ ] Goldens for iOS and Android variants in English and Khmer; gallery entries added; routes and deep links untouched
- [ ] Definition of Done in doc 06 met

## Gates (T2)
- G1 scope · G2 static checks · G3 tests · G4 run on iOS simulator + Android emulator + Chrome · G5 code review by a separate agent · G7 docs sync · G8 commit message · G11 changelog
