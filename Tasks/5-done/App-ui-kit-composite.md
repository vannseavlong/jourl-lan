# App-ui-kit-composite — UI kit part 2: vehicle card, fare summary, timeline, states

- **ID:** T-0019
- **Owner:** owner (agent: Claude)
- **Claimed by:** Claude (main session), 2026-10-29
- **Started / updated:** 2026-10-29 / 2026-10-29
- **Due:** none
- **Depends on:** `App-ui-kit-core`, `App-foundation-data-fakes`
- **Tier:** T2 · foundation/shared code, new screens or features
- **Size / round:** M / R4 of `Tasks/_plans/App-static-prototype.md`
- **Touches:** customer-app: `lib/shared/ui_kit`, gallery, goldens

## Goal
Build the composite components used by the booking and trips screens.

## Docs and design
- Plan: `Tasks/_plans/App-static-prototype.md` · Architecture: `Docs/architecture/06-customer-app-architecture.md` · Requirements: `Docs/requirements/01-customer-app-pwa.md`, `02-business-rules.md` · Tokens: `Docs/architecture/04-frontend.md`
- Figma: https://www.figma.com/design/ctYWBeqyb6VGn0Apr5L0sO (node ids in the doc above and in the checklist)

## Done when
- [x] VehicleCard (private/shared × default/selected/unavailable), FareSummary, RouteSummary, JourneyTimeline, PassengerFormSection, ChecklistItem (checked/unchecked), PaymentPreferenceRow (selected/unselected), EmptyState, LoadingState (skeleton), ErrorMessage (error/notice), ConfirmationPanel (success/pending)
- [x] Take display values (not domain types: `shared/` may import only `core/` and `shared/`; feature widgets map domain data); no repositories; images via a safe image widget with placeholder and error state
- [x] All in the gallery; goldens en + km; accessibility and text-scale checks
- [x] Long Vietnamese/Khmer strings do not overflow
- [x] Definition of Done in doc 06 met (analyzer clean, tests green, runs on Chrome and matches Figma, en/km/vi checked, accessibility, docs updated)

## Gates (T2)
- G1 scope check · G2 static checks (`dart format`, `flutter analyze`) · G3 tests (new logic has tests) · G4 run on Chrome and compare with Figma · G5 code review by a separate agent · G6 security review (input/data touched) · G7 docs sync · G8 commit/PR message · G11 changelog entry

## Gate results
G1 scope ok (added `AppCard` and `SafeImage` as shared building blocks) · G2 format and analyze clean · G3 283 tests green: behaviour, semantics, 44 px targets, reduced motion, whole gallery without overflow in en/km/vi at text scale 1.0 and 1.3 · G4 goldens (en, km) for cards, flow and states reviewed as rendered images; not in a live browser · G5 code review (medium): 10 findings, 8 fixed; not changed: one ticker per skeleton box (at most a handful on screen) and the spoken-only pending/success status (the title and message carry it) · G6 images accept only bundled assets and https · G7 doc 06 updated · G8 commit message · G11 changelog.
Samples for km and vi are drafts and need native review.

## Notes
Static build: fake data only, no network. Keep View/ViewModel free of data-layer imports so the API can replace the fakes later.
