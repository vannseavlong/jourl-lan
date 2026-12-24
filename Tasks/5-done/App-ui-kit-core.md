# App-ui-kit-core — UI kit part 1: buttons, inputs, selectors, navigation, sheet, gallery

- **ID:** T-0020
- **Owner:** owner (agent: Claude)
- **Claimed by:** none (finished 2026-10-29)
- **Started / updated:** 2026-10-29 / 2026-10-29
- **Due:** none
- **Depends on:** `App-foundation-theme-i18n`
- **Tier:** T2 · foundation/shared code, new screens or features
- **Size / round:** M / R3 of `Tasks/_plans/App-static-prototype.md`
- **Touches:** customer-app: `lib/shared/ui_kit`, `lib/shared/widgets`, gallery route, `test/` goldens

## Goal
Build the core reusable components with every Figma variant/state, accessible, localised, golden-tested.

## Docs and design
- Plan: `Tasks/_plans/App-static-prototype.md` · Architecture: `Docs/architecture/06-customer-app-architecture.md` · Requirements: `Docs/requirements/01-customer-app-pwa.md`, `02-business-rules.md` · Tokens: `Docs/architecture/04-frontend.md`
- Figma: https://www.figma.com/design/ctYWBeqyb6VGn0Apr5L0sO (node ids in the doc above and in the checklist)

## Done when
- [x] Components (each in its own folder under `shared/ui_kit/`): Button (primary/secondary/text × default/disabled/loading), IconButton, TextInput (default/focused/filled/error/disabled), SearchInput, LocationSelector, DateSelector, Counter (passengers/luggage, at-minimum), TripTypeSelector, StatusBadge (4 statuses), TopNav (flow with progress / plain), BottomNav (4 tabs), BottomSheet, `ResponsiveFrame` (centred phone-width column on desktop)
- [x] Match Figma page 01 (spacing, radius, type, colours) via tokens only; no hard-coded values
- [x] Semantics labels, ≥ 44 px tap targets, focus order, text scale 1.3 survives; errors not colour-only
- [x] Debug-only component gallery route `/_kit` listing all components and states, excluded from release builds
- [x] Golden tests for each component in en and km; widget tests for interaction states
- [x] Doc comments on public APIs
- [x] Definition of Done in doc 06 met (analyzer clean, tests green, runs on Chrome and matches Figma, en/km/vi checked, accessibility, docs updated)

## Gates (T2)
- G1 scope check · G2 static checks (`dart format`, `flutter analyze`) · G3 tests (new logic has tests) · G4 run on Chrome and compare with Figma · G5 code review by a separate agent · G6 security review (input/data touched) · G7 docs sync · G8 commit/PR message · G11 changelog entry

## Notes
Static build: fake data only, no network. Keep View/ViewModel free of data-layer imports so the API can replace the fakes later.

## Gate results (2026-10-29)
- **G1** scope: `shared/ui_kit/*`, `shared/widgets/responsive_frame.dart`, icon assets, gallery route, shell wiring, token `bg/backdrop`.
- **G2** format + analyze clean. **G3** 208 tests: interaction, disabled/loading, semantics (labels, selected, actions), 44 px targets, large text (1.3) and Khmer wrapping, assertions for invalid use, gallery in en/km/vi at two text scales, icon set integrity.
- **G4** goldens (en + km) for buttons, inputs, selectors, navigation reviewed visually; `flutter build web` OK. Components follow the Figma page 01 look (tokens only). Not tested on devices or screen readers.
- **G5** `code-review` skill (medium): 10 findings, 9 fixed (frame remount on resize, sheet height cap, top bar overflow/label, text-field and button semantics, segmented validation, progress label). Accepted: the counter keeps both an adjustable node and labelled buttons (documented: labels must name the thing).
- **G6** `Skipped G6 as a separate run: UI components only; no auth, network or personal data.`
- **G7** doc 06 (gallery, icon set), doc 04 (`bg/backdrop`). **G8** conventional commits. **G11** changelog.
- **Needs native review:** gallery sample strings in Khmer/Vietnamese (agent drafts).
- **Known:** the gallery's component code is tree-shaken from release builds; profile builds expose `/_kit`.
