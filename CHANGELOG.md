# Changelog

Merges to `main` across all projects, newest first. Tags: `[Web]`/`[App]`/`[API]`. Format and rules: `Tasks/README.md`.

## 2026-12-24 · [App] chore(app): iOS CocoaPods integration files
- Owner: owner
- Task: none
- Branch/PR: `main`, commit `65f340e`
- What changed: added `ios/Podfile.lock` and the CocoaPods references in the Xcode project and workspace.
- Needs: none

## 2026-10-30 · [App] feat(app): My Trips and Trip Details with cancel, change request and preview tools
- Owner: owner (agent: Claude)
- Task: Tasks/5-done/App-my-trips.md
- Branch/PR: feat/my-trips · merged locally (no remote yet)
- What changed: My Trips (Upcoming/Past, badges, empty states) and Trip Details (itinerary with estimated times, vehicle, passengers, price snapshot, reminders, Contact support, change request, cancel with fee preview); preview tools standing in for operations; booking references now start with `KC-`; new shared trip card, route recap and info notice.
- Needs: native review of the new Khmer and Vietnamese strings; Figma still shows the wrong weekday for 14 Nov 2026 (`App-design-gaps`)

## 2026-10-30 · [App] feat(app): vehicle details screen with quote, time choice and expiry
- Owner: owner (agent: Claude)
- Task: Tasks/5-done/App-vehicle-details.md
- Branch/PR: feat/vehicle-details · merged locally (no remote yet)
- What changed: Vehicle details (photo, tag, facts confirmed for the service, illustrative-only block, policy notes, fare summary from the quote, departure-time chips, pinned total and Continue); quote expiry with refresh; round trips priced together; shared bottom action bar.
- Needs: native review of the new Khmer and Vietnamese strings

## 2026-10-29 · [App] feat(app): Help and Profile screens
- Owner: owner (agent: Claude)
- Task: Tasks/5-done/App-help-profile.md
- Branch/PR: feat/help-profile · merged locally (no remote yet)
- What changed: Help (FAQ search, copyable chat and call details, cancellation terms, FAQ answers) and Profile (guest from the latest booking, live language, stored notification toggles, privacy placeholders, confirmed Delete my data); new shared settings, tile, banner, accordion, avatar, switch and destructive button components; the two tabs no longer say "Coming soon".
- Needs: native review of the new Khmer and Vietnamese strings; real calling and linking with the launch work

## 2026-10-29 · [App] feat(app): search results screen with filters, states and round-trip selection
- Owner: owner (agent: Claude)
- Task: Tasks/5-done/App-search-results.md
- Branch/PR: feat/search-results · merged locally (no remote yet)
- What changed: "Choose your ride" screen (route recap, All/Private/Shared filters, ride cards, loading, empty day with nearby dates, sold-out and too-small reasons, retryable error, outbound then return for round trips); ride choices kept in the booking draft; vehicle card reworked to the Figma layout; new filter chips.
- Needs: native review of the new Khmer and Vietnamese strings; Vehicle Details (next) to pick a departure time

## 2026-10-29 · [App] feat(app): KOCHAR launcher icons for iOS and Android
- Owner: owner (agent: Claude)
- Task: follow-up of Tasks/5-done/App-rebrand-kochar.md (T1, icons only)
- Branch/PR: feat/app-icons · merged locally (no remote yet)
- What changed: iOS AppIcon set and Android legacy and adaptive icons generated from the brand mark; export and flatten scripts in `tool/brand/`.
- Needs: per-flavor icons (dev badge) with `App-flavors-and-build-config`

## 2026-10-29 · [App] feat(app): UI kit part 2 - vehicle card, fare summary, timeline and states
- Owner: owner (agent: Claude)
- Task: Tasks/5-done/App-ui-kit-composite.md
- Branch/PR: feat/ui-kit-composite · merged locally (no remote yet)
- What changed: vehicle card (private/shared, selected, unavailable), fare and route summaries, journey timeline, passenger form section, checklist item, payment preference row, empty, loading (skeleton), error/notice and confirmation components, plus a shared card and a safe image; gallery and goldens in en/km.
- Needs: native review of the new Khmer and Vietnamese sample strings

## 2026-10-29 · [App] feat(app): rename product to KOCHAR and add the brand mark
- Owner: owner (agent: Claude)
- Task: Tasks/5-done/App-rebrand-kochar.md
- Branch/PR: feat/rebrand-kochar · merged locally (no remote yet)
- What changed: product name KOCHAR (គោចរ) in the app, web and store metadata; one-colour logo mark in brand green (`Docs/brand/`) with a BrandMark widget; favicon and PWA icons regenerated.
- Needs: iOS and Android launcher icons (with flavors); domain and trademark check

## 2026-10-29 · [App] feat(app): Explore screen, shared booking draft and month calendar
- Owner: owner (agent: Claude)
- Task: Tasks/5-done/App-explore.md
- Branch/PR: feat/explore · merged locally (no remote yet)
- What changed: Explore screen (search form, city and date sheets, popular routes, trust points, language picker), booking draft shared by the whole flow and kept 24 h, incoming-link prefill, calendar component, en/km/vi strings.
- Needs: native review of new Khmer/Vietnamese strings

## 2026-10-29 · [App] feat(app): UI kit part 1 - core components, icon set and gallery
- Owner: owner (agent: Claude)
- Task: Tasks/5-done/App-ui-kit-core.md
- Branch/PR: feat/ui-kit-core · merged locally (no remote yet)
- What changed: button, icon button, text and search inputs, location/date selectors, counter, segmented control, status badge, top bar, bottom navigation, bottom sheet, phone-width frame, 42-icon SVG set and a dev-only component gallery at `/_kit`; shell uses the kit bottom nav.
- Needs: native review of gallery sample strings

## 2026-10-29 · [App] feat(app): domain model, repository interfaces and fake data layer
- Owner: owner (agent: Claude)
- Task: Tasks/5-done/App-foundation-data-fakes.md
- Branch/PR: feat/data-fakes · merged locally (no remote yet)
- What changed: pure-Dart domain, validators, cancellation maths and repository interfaces; fake repositories that follow the business rules and persist trips locally; three-language seed content; placeholder images; per-feature providers (fake or api) and preview-only status controls.
- Needs: native review of Khmer/Vietnamese content; real support contacts; licensed images before launch

## 2026-10-29 · [App] feat(app): design tokens, theme, bundled fonts and en/km/vi localisation
- Owner: owner (agent: Claude)
- Task: Tasks/5-done/App-foundation-theme-i18n.md
- Branch/PR: feat/theme-i18n · merged locally (no remote yet)
- What changed: typed design tokens and one token-built theme; Inter + Noto Sans Khmer bundled; English, Khmer, Vietnamese localisation with persisted language choice and selector; money/date/number formatters (Western digits, Indochina Time); shell screens localised; golden specimens.
- Needs: native review of the Khmer and Vietnamese drafts

## 2026-10-29 · [App] feat(app): scaffold customer app architecture and engineering standards
- Owner: owner (agent: Claude)
- Task: Tasks/5-done/App-foundation-scaffold.md
- Branch/PR: feat/foundation-scaffold · merged locally (no remote yet)
- What changed: Flutter app + PWA project with feature-first MVVM layering, Riverpod, go_router tab shell, error/logging/storage ports, strict lints, architecture test, secret-scan hook, draft web security headers, tool scripts.
- Needs: none (static fake data; Android release signing not configured — do not publish)
