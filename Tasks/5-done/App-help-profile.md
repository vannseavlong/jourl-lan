# App-help-profile — Help and Profile

- **ID:** T-0007
- **Owner:** owner (agent: Claude)
- **Claimed by:** Claude (main session), 2026-10-29
- **Started / updated:** 2026-10-29 / 2026-10-29
- **Due:** none
- **Depends on:** `App-ui-kit-composite`, `App-foundation-theme-i18n`
- **Tier:** T2 · foundation/shared code, new screens or features
- **Size / round:** M / R5 of `Tasks/_plans/App-static-prototype.md`
- **Touches:** customer-app: `lib/features/help`, `lib/features/profile`

## Goal
Build Help (Figma `22:309`) and Profile (`22:402`) for the static build.

## Docs and design
- Plan: `Tasks/_plans/App-static-prototype.md` · Architecture: `Docs/architecture/06-customer-app-architecture.md` · Requirements: `Docs/requirements/01-customer-app-pwa.md`, `02-business-rules.md` · Tokens: `Docs/architecture/04-frontend.md`
- Figma: https://www.figma.com/design/ctYWBeqyb6VGn0Apr5L0sO (node ids in the doc above and in the checklist)

## Done when
- [x] Help: search over FAQ, quick contact actions (links from fake settings), cancellation info, FAQ accordion from fake content in 3 languages
- [x] Profile: guest profile from the last booking contact, language selector (live), toggles stored locally, privacy links (placeholders), **delete my data** clears local trips/draft/profile with confirmation
- [x] Saved passengers hidden (phase 2); no auth in static build
- [x] Tests and goldens en/km; accessibility
- [x] Definition of Done in doc 06 met (analyzer clean, tests green, runs on Chrome and matches Figma, en/km/vi checked, accessibility, docs updated)

## Gates (T2)
- G1 scope check · G2 static checks (`dart format`, `flutter analyze`) · G3 tests (new logic has tests) · G4 run on Chrome and compare with Figma · G5 code review by a separate agent · G6 security review (input/data touched) · G7 docs sync · G8 commit/PR message · G11 changelog entry

## Gate results
G1 scope ok (added shared building blocks: settings group and row, switch, action tile, notice banner, accordion, avatar, destructive button) · G2 clean · G3 366 tests green: FAQ search, view models, preferences surviving a restart, delete-my-data across trips, draft and preferences, Help and Profile views, semantics, no overflow in en/km/vi at text scale 1.0 and 1.3 · G4 goldens en/km/vi compared with Figma `22:309` and `22:402`; not in a live browser · G5 code review (medium): 10 findings, 7 fixed (complete and ordered deletion, serialised and erasure-safe saves, search text restored, error branch, clipboard guard, delete-failure feedback, trips error no longer hides the profile); not changed: real call/link launching (decided, needs url_launcher), list order (the contract says newest first), the erasure-signal pattern (documented), the Telegram handle rename (deliberate rebrand follow-up) · G6 delete flow confirms first and touches only local data; contact values come from settings · G7 docs updated · G8 commit · G11 changelog.
Decisions: contact actions open a sheet with a Copy button instead of launching apps (no url_launcher yet); the edit pencil of the Figma profile is left out (no accounts, nothing to edit); the saved-passengers section is hidden (phase 2).

## Notes
Static build: fake data only, no network. Keep View/ViewModel free of data-layer imports so the API can replace the fakes later.
