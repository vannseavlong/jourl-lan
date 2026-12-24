# Admin portal — requirements

Status: draft v1 · 2026-10-29. Internal web app for operations, admin, finance, content and (later) marketing. **No Figma design exists yet**; it needs one (wireframes + key screens) before build tasks start. Business rules are in [02-business-rules.md](02-business-rules.md).

## Users and roles
Roles are permission bundles; a user can hold more than one. Permissions are checked on the API, not only hidden in the UI.

| Role | Can |
|---|---|
| Super admin | Everything, including users/roles, settings, audit log |
| Operations | Bookings, dispatch, customers, drivers/vehicles, availability |
| Finance | Payments ledger, refunds, payouts (P2), reports, exports |
| Content/Marketing | Content (FAQ, checklist, banners, popular routes), campaigns (P2), marketing report |
| Support (read + notes) | View bookings/customers, add notes, no price or money edits |
| Driver (P2) | Driver portal only (see [04-driver-onboarding-and-portal.md](04-driver-onboarding-and-portal.md)) |

Security: email + password with **2FA (TOTP) required for admin roles**, session timeout, login throttling, every write recorded in the **audit log**.

## Modules and phase

| Module | Phase 1 (launch) | Later |
|---|---|---|
| **Dashboard** | New requests awaiting action (with overdue), today/tomorrow departures, unassigned trips, bookings this week, simple revenue | P2 charts; P3 growth/marketing widgets |
| **Bookings** | List + filters (status, date, route, service, source, payment), detail with timeline, internal notes, **create booking for a customer** (phone/chat), confirm/decline, cancel (policy + override), edit pickup/notes/time, assign driver + vehicle, **driver brief** (copy/print), record payment/refund, resend e-ticket, CSV export | P2: driver acceptance state, bulk actions |
| **Operations board** | Departures for the next days grouped by route/time with seats/vehicles, unassigned flags, overdue confirmations | P2: driver responses, live status |
| **Catalog** | Cities, pickup points, service zones, routes (both directions), services, vehicle types (capacity, images, copy), time slots, **fares with versions, effective dates, price preview and change log**, fee, **driver rates** (default driver cost per route × vehicle type), availability and blackout dates. Fares and driver rates are the most-edited screens: they must be fast and safe (see business rules §3a) | P2: promo-aware pricing; P3: dynamic pricing rules |
| **Customers** | List/search, detail with bookings, notes, delete/anonymise request handling | P2 segments, tags; P3 loyalty |
| **Drivers & vehicles** | Driver and vehicle records (docs on file, status active/paused), **driver applications review queue** (from landing), approve → creates driver record | P2 invite to portal, document expiry alerts, ratings, performance |
| **Content (CMS)** | FAQ, cross-border checklist (versioned), policies/terms text, popular routes, trust block, banners/announcements, email templates, translations per language, "legal reviewed" flag | P2 announcements to drivers, blog |
| **Finance** | Payments ledger (manual entries), refund tracking, per-booking driver cost (what we pay the driver), revenue/cost report, CSV export | P2 driver payouts/settlements, invoices, gateway reconciliation; P3 accounting export |
| **Marketing overview** | Bookings by source/UTM/referrer, funnel counts (from app events) | P2 promo codes, campaigns, referral; P3 attribution and cohort dashboards |
| **Settings** | Contact channels/hours, SLA and hold times, cancellation policy, fees, notification templates, languages, ops Telegram chat id | P2 integrations |
| **Users & audit** | Admin users, roles, 2FA reset, audit log viewer | – |

**Small team note:** the team starts with one or two people, so phase 1 ships two practical roles (Super admin, Operations) on top of the full permission model; the other roles above are switched on by configuration when more staff join. 2FA stays mandatory.

## Key behaviours
- **Request inbox:** new `requested` bookings are the home screen of operations; actions are one tap: *Confirm*, *Decline* (reason + suggest alternative), *Call/Message* (tel:/Telegram deep links).
- **Confirm** requires: capacity check passes (override with reason), driver or "reserved" assignment, and sends the e-ticket email.
- **Driver brief:** generated from the booking: route, time, pickup point + notes + map link, customer name/phone, passengers/luggage, special requests, price to collect (if pay-driver). Copyable text for Telegram/WhatsApp and a printable view.
- **Create booking for customer** uses the same pricing/capacity engine as the app (never a separate price path), with source `ops-phone`/`ops-chat`.
- **Price overrides** are allowed only with `finance` or `super admin` role, with reason, and are logged.
- **Everything configurable shows a preview** of how it appears in the app/landing before publish (content and fares).
- **Exports** (CSV) respect role permissions and are audit-logged (personal data).

## Non-functional
- Desktop-first, usable on tablet; dense tables, saved filters, keyboard-friendly; same brand tokens as the app but a denser density.
- Page load of lists < 2 s for 10 k rows (server pagination).
- Time zone shown: Asia/Phnom_Penh; dates unambiguous (`14 Nov 2026`).
- Accessibility: keyboard navigation, contrast per tokens.
- English only in phase 1 for admin UI; content fields are multilingual.

## Design gaps
Admin/driver portal screens do not exist in Figma. Needed before build: information architecture, navigation, table/detail patterns, booking detail, request inbox, catalog forms, content editor, dashboard. Planned as design tasks in the master plan.

## API dependencies
`/v1/admin/*` — see [../api/00-api-overview.md](../api/00-api-overview.md).
