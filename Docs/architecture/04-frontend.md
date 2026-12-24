# Frontend architecture and design tokens

Status: draft v1 · 2026-10-29. Covers `customer-app/` (Flutter app + PWA), `admin-web/` (React), `landing-web/` (Next.js). Single home for **design tokens**.

## Design tokens (source: Figma file `ctYWBeqyb6VGn0Apr5L0sO`, page 01 and its variables)

| Token | Value | Use |
|---|---|---|
| `bg/app` | `#F8F6F0` (ivory) | Screen background |
| `bg/backdrop` | `#EDEBE3` | Desktop-web backdrop around the phone-sized column |
| `bg/surface` | `#FFFFFF` | Cards, sheets, inputs |
| `bg/selected` | `#E8EEE7` (sage) | Selected rows, chips, icon tiles |
| `bg/brand` | `#174C3C` (forest) | Primary actions |
| `bg/accent-soft` | `#FBF1E0` | Notices, pending, illustrative blocks |
| `bg/error-soft` | `#F8E7E5` | Error banners, cancelled |
| `bg/success-soft` | `#E3F1E8` | Confirmed, available |
| `text/primary` | `#1F2925` (ink) | Main text |
| `text/secondary` | `#56655B` | Supporting text (6.2:1 on white) |
| `text/tertiary` | `#718176` | Icons, placeholders, disabled only (4.1:1 — not for essential text) |
| `text/on-brand` | `#FFFFFF` | Text on forest |
| `text/brand` | `#174C3C` | Links, active tab |
| `text/error` / `status/error` | `#B94338` | Errors |
| `text/success` / `status/success` | `#2F7A4F` | Success |
| `accent/amber` | `#E7AD62` | Small highlights, destination marker, active tab tick |
| `border/default` | `#E5E7E1` | Dividers, outlines |

Spacing (4 pt): 4, 8, 12, 16, 20, 24, 32, 40. Screen padding 20, card padding 16, section gap 24.
Radius: sm 8, md 12 (inputs), 14 (buttons), lg 16 (cards), 24 (sheet top), full (chips/badges).
Type (Inter): Display 34/40 bold · Title/Screen 24/30 semibold · Title/Section 18/24 semibold · Fare/Large 28/32 bold · Fare/Default 18/24 bold · Body/Large 16/24 · Body/Default 14/20 · Body/Strong 14/20 semibold · Label 12/16 medium · Overline 12/16 semibold caps · Button 16/20 semibold · Caption 12/16.
Elevation: Elevation/1 (0,2,12 @6 %), Elevation/2 (0,8,24 @10 %), Sheet-up (0,-4,20 @12 %). Default separation is a 1 px border.
In code: tokens are typed constants in `core/design` (`AppColors`, `AppSpacing`, `AppRadius`, `AppElevation`, `AppTypography`), read through `context.tokens.text`; a contract test fails if a value drifts from this table.

Fonts by language: Latin and **Vietnamese** → Inter (supports Vietnamese diacritics); **Khmer** → Noto Sans Khmer (bundled/self-hosted; Inter has no Khmer glyphs). Khmer needs ~1.5× line height and taller clip boxes; test with real strings. Vietnamese strings run ~15–30 % longer than English: no fixed-width labels. Fall back gracefully on missing glyphs.
Icons: 24 px grid, 1.75 px stroke, rounded; sizes 16/20/24. Touch targets ≥ 44. Minimum text 12.

Rule: tokens are defined **once** (a JSON export from Figma, kept in `Docs/architecture/tokens.json` when created by the first foundation task) and mapped by each repo into Flutter `ThemeData`, Tailwind theme, and CSS variables. No hard-coded colours in feature code.

## Customer app + PWA (`customer-app/`)
Structure, MVVM layering, state, routing, testing, code standards and SSDLC controls: **[06-customer-app-architecture.md](06-customer-app-architecture.md)** (single home; not repeated here).
- **UI kit** mirrors the Figma components (Button, IconButton, TextInput, SearchInput, LocationSelector, DateSelector, Counter, TripTypeSelector, VehicleCard, FareSummary, RouteSummary, JourneyTimeline, PassengerFormSection, StatusBadge, ChecklistItem, PaymentRow, TopNav, BottomNav, BottomSheet, EmptyState, LoadingState, ErrorMessage, ConfirmationPanel) with the same variants/states; golden tests per component.
- **API:** generated Dart client from the OpenAPI spec; error codes mapped to localised messages; idempotency key per submit.
- **PWA specifics:** manifest, icons, service worker with versioned update prompt, offline shell, install prompt on supported browsers, desktop centred column (max width ~480), responsive breakpoints for tablets.
- **Storage:** draft in local storage; tokens in secure storage (mobile) / memory + refresh handling (web) with strict CSP.

## Admin portal (`admin-web/`)
React + Vite + TypeScript. Feature folders per module (bookings, catalog, customers, drivers, content, finance, marketing, settings, users). Generated TypeScript client from OpenAPI; TanStack Query for data; TanStack Table with server pagination/filters; react-hook-form + zod; role-aware routing and menu; global toast/error handling; audit-friendly confirm dialogs for destructive actions; same tokens, denser spacing. Driver portal (phase 2) is a route tree under the same app with its own layout and role guard.

## Landing website (`landing-web/`)
Next.js (App Router), static generation with on-publish revalidation from the CMS endpoints, per-language routes, Tailwind with the shared tokens, image optimisation, sitemap/robots/structured data, forms posting to `/v1/public/*` with the bot challenge.

## Shared principles
- One language of UI states: loading, empty, error, success, disabled — consistent components.
- All user-facing strings externalised; no concatenated sentences.
- Feature flags (remote config) for risky UI changes.
- Analytics events defined in a single list ([../requirements/01-customer-app-pwa.md](../requirements/01-customer-app-pwa.md)).
- Accessibility baseline: WCAG AA.
