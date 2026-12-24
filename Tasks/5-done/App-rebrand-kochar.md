# App-rebrand-kochar — rename the product to KOCHAR and add the new logo

- **ID:** T-0018
- **Owner:** owner (agent: Claude)
- **Claimed by:** Claude (main session), 2026-10-29
- **Started / updated:** 2026-10-29 / 2026-10-29
- **Due:** none
- **Depends on:** none (best done before `App-flavors-and-build-config` and `App-pwa-static-preview`)
- **Tier:** T2 · touches shared strings, app metadata and assets across the app
- **Size / round:** S
- **Touches:** customer-app: `lib/core/l10n/arb`, `web/`, `android/`, `ios/Runner/Info.plist`, `pubspec.yaml`, `assets/brand`, `lib/shared/ui_kit` (brand mark widget), explore header; root docs

## Goal
Replace "Quiet Journey" with **KOCHAR · គោចរ** everywhere users or stores see it, and use the new mark.

## Docs and design
- Brand: `Docs/brand/README.md` · Decision: `Docs/requirements/08-business-inputs.md` A1

## Done when
- [x] `BrandMark` widget (SVG from `assets/brand`) and wordmark used in the Explore header and splash; gallery entry and golden
- [x] Display name in the three ARB files, `web/index.html`, `manifest.json` (name, short_name), Android label, iOS `CFBundleDisplayName`; Khmer shows គោចរ
- [x] Web icons: favicon and PWA any/maskable 192/512, plus a 1024 px master (`tool/brand/export_icons_test.dart`). iOS and Android launcher icons were added afterwards (branch `feat/app-icons`); per-flavor variants stay in `App-flavors-and-build-config`
- [x] Dart package id `quiet_journey`: kept (internal, no user impact; renaming touches every import). Revisit only if it ever leaks to users
- [x] Docs: product name in `Docs/README.md`, requirements 00 and 05, master plan, root `CLAUDE.md`
- [x] Goldens regenerated (en/km/vi); no "Quiet Journey" left in user-visible text (grep)
- [ ] Native review of the Khmer and Vietnamese taglines that mention the old name

## Gates (T2)
G1 scope · G2 static checks · G3 tests · G4 run on Chrome, check icon and title · G5 review · G7 docs sync · G8 commit message · G11 changelog

## Gate results
G1 scope ok · G2 clean · G3 264 tests green · G4 icon and Explore header checked as rendered images; not in a live browser · G7 docs updated · "Quiet Journey" no longer appears in user-visible text or store metadata. The Khmer name appears as app name in km; en and vi show KOCHAR.
Native Khmer/Vietnamese taglines did not mention the old name, so no review is needed for the rename.
