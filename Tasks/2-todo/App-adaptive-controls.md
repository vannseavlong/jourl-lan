# App-adaptive-controls — Adaptive kit controls (switch, sheets, dialogs, segmented, inputs)

- **ID:** T-0022
- **Owner:** owner (agent: Claude)
- **Claimed by:** none
- **Started / updated:** – / 2026-10-30
- **Due:** none
- **Depends on:** `App-platform-style`
- **Tier:** T2 · edits shared UI-kit components
- **Size / round:** M / N2 of `Tasks/_plans/App-native-ux.md`
- **Touches:** customer-app: `lib/shared/ui_kit/app_switch/`, `bottom_sheet/`, `segmented_control/`, `text_input/`, `search_input/`, `choice_chips/`, `button/`, `counter/`, `gallery/`, their tests and goldens

## Goal
Controls look and behave like the platform's own on iOS and Android, keep the brand tokens, and stay Material on web.

## Docs and design
- Architecture: `Docs/architecture/06-customer-app-architecture.md` ("Native UX and platform interop") · Plan: `Tasks/_plans/App-native-ux.md` · Tokens: `Docs/architecture/04-frontend.md`

## Done when
- [ ] `AppSwitch` adaptive (iOS switch / Material switch) with unchanged public API
- [ ] `showAppBottomSheet` plus a new `showAppActionSheet` and `showAppDialog`: iOS action sheet and dialog styling and drag behaviour, Material sheet on Android/web; the help contact sheet and delete-data confirm use them with no feature change
- [ ] Segmented control, text input (clear button, keyboard action, autofill hints, selection handles), search input, chips, counter and buttons: press feedback, haptics (via `Haptics`) and shape per platform
- [ ] Every component keeps all states, semantics, tap target ≥ 44 and contrast; no hard-coded colours (tokens only)
- [ ] Goldens for iOS and Android variants in English and Khmer; the `/_kit` gallery has a platform switch at the top
- [ ] Public APIs unchanged (display values only); existing feature tests still pass
- [ ] Definition of Done in doc 06 met

## Gates (T2)
- G1 scope · G2 static checks · G3 tests · G4 run on iOS simulator + Android emulator + Chrome · G5 code review by a separate agent · G7 docs sync · G8 commit message · G11 changelog
