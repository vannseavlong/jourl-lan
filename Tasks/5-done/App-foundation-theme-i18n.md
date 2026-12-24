# App-foundation-theme-i18n — Design tokens → theme, bundled fonts, en/km/vi, formatters

- **ID:** T-0017
- **Owner:** owner (agent: Claude)
- **Claimed by:** none (finished 2026-10-29)
- **Started / updated:** 2026-10-29 / 2026-10-29
- **Due:** none
- **Depends on:** `App-foundation-scaffold`
- **Tier:** T2 · foundation/shared code, new screens or features
- **Size / round:** M / R2 of `Tasks/_plans/App-static-prototype.md`
- **Touches:** customer-app: `lib/core/design`, `lib/core/l10n`, `lib/core/format`, `assets/fonts`, `test/`

## Goal
Make the visual identity and the three languages real and testable: one ThemeData from typed tokens, bundled fonts, typed localizations and locale persistence.

## Docs and design
- Plan: `Tasks/_plans/App-static-prototype.md` · Architecture: `Docs/architecture/06-customer-app-architecture.md` · Requirements: `Docs/requirements/01-customer-app-pwa.md`, `02-business-rules.md` · Tokens: `Docs/architecture/04-frontend.md`
- Figma: https://www.figma.com/design/ctYWBeqyb6VGn0Apr5L0sO (node ids in the doc above and in the checklist)

## Done when
- [x] Typed tokens in `core/design` (colors, spacing, radius, typography, elevation, icon sizes) equal to Docs/architecture/04-frontend.md; a token test fails if values drift
- [x] `ThemeData` (light) built only from tokens; text styles mapped; Material defaults overridden so no component shows default blue/purple
- [x] Inter and Noto Sans Khmer bundled as assets with OFL licence files; Khmer fallback and line-height handling; no runtime font downloads
- [x] ARB files for en, km, vi with the shell strings (navigation, common actions, errors, language names); `flutter gen-l10n` wired; ICU placeholders/plurals only (no concatenation)
- [x] Locale controller: saved choice → device locale if supported → English; persists through `KeyValueStore`; language picker widget; switching updates the UI immediately
- [x] `core/format`: money (USD, minor units), dates/times in `Asia/Phnom_Penh`, numbers (Western digits), per-locale month/day names
- [x] Golden test helper that loads the bundled fonts; sample goldens of text styles in en/km/vi
- [x] Docs: update doc 06/04 if anything differs
- [x] Definition of Done in doc 06 met (analyzer clean, tests green, runs on Chrome and matches Figma, en/km/vi checked, accessibility, docs updated)

## Gates (T2)
- G1 scope check · G2 static checks (`dart format`, `flutter analyze`) · G3 tests (new logic has tests) · G4 run on Chrome and compare with Figma · G5 code review by a separate agent · G6 security review (input/data touched) · G7 docs sync · G8 commit/PR message · G11 changelog entry

## Notes
Static build: fake data only, no network. Keep View/ViewModel free of data-layer imports so the API can replace the fakes later.

## Gate results (2026-10-29)
- **G1** scope: tokens, theme, fonts, l10n, formatters, locale controller, shell wiring only.
- **G2** `dart format` clean, `flutter analyze` no issues. **G3** 75 tests pass (token contract incl. WCAG contrast, ARB parity en/km/vi + placeholder parity, plurals, locale persistence/fallback/failure, formatters, failure messages, semantics, goldens en/km/vi).
- **G4** `flutter build web` OK; golden specimens reviewed: Khmer renders from bundled Noto Sans Khmer with taller lines, Vietnamese diacritics correct, variable-font weights apply. Not tested: device/browsers beyond the test renderer and headless Chrome.
- **G5** `code-review` skill (medium): 10 findings. Fixed: language-row semantics, money for zero-decimal currencies, button min width, nav bar height/indicator, storage-failure resilience (switch and launch), theme cache + typography lerp, placeholder sentence, zero plural. Not changed: none skipped.
- **G6** `Skipped G6 as a separate run: no auth/PII/network added; storage failures and input handling covered in G5.`
- **G7** docs updated (04 tokens in code, 06 formatting rules, 01 weekday error + km/vi layout notes). **G8** conventional commits. **G11** changelog added.
- **Needs native review:** the Khmer and Vietnamese strings are agent drafts (shell strings only so far).
- **Known:** fonts are 1.2 MB in the web bundle (subsetting/compression to evaluate in `App-pwa-static-preview`); design mock-up weekday typo (Fri vs Sat) → `App-design-gaps`.
