# Data model (planned)

Status: draft v1 · 2026-10-29. Logical model for phase 1 with phase 2 hooks. Final names/types are decided in task `API-data-model` (T3: schema). Business meaning: [../requirements/02-business-rules.md](../requirements/02-business-rules.md).

```mermaid
erDiagram
  CITY ||--o{ LOCATION : has
  CITY ||--o{ ZONE : has
  CITY ||--o{ ROUTE : "origin/destination"
  ROUTE ||--o{ SLOT : offers
  ROUTE ||--o{ FARE_RULE : priced_by
  VEHICLE_TYPE ||--o{ FARE_RULE : priced_by
  SERVICE ||--o{ FARE_RULE : priced_by
  SLOT ||--o{ AVAILABILITY : capacity
  CUSTOMER ||--o{ BOOKING : makes
  BOOKING ||--o{ BOOKING_LEG : has
  BOOKING ||--o{ PASSENGER : has
  BOOKING ||--o{ PRICE_LINE : snapshot
  BOOKING ||--o{ BOOKING_EVENT : log
  BOOKING ||--o{ PAYMENT : paid_by
  BOOKING ||--o{ ASSIGNMENT : dispatched_as
  DRIVER ||--o{ ASSIGNMENT : receives
  DRIVER ||--o{ VEHICLE : operates
  DRIVER_APPLICATION ||--o| DRIVER : approved_to
  ADMIN_USER ||--o{ AUDIT_LOG : writes
```

## Entities

**Catalog (admin-managed)**
- `city` (code, names[lang], country, active) · `location` (city, name[lang], address, lat/lng, instructions, type: pickup_point) · `zone` (city, name[lang], accepts_custom_address).
- `route` (origin city, destination city, active, typical_duration_min, border_note_ref) — directions are separate rows.
- `service` (`private`|`shared`, fare_basis) · `vehicle_type` (code, names, max_passengers, max_luggage, image, example_model, description[lang]).
- `slot` (route, service, time of day, days of week, valid from/to, surcharge) — a recurring bookable departure time; **departure** instances for shared service = slot × date with `seats_total`.
- `availability` (route, slot, vehicle_type or departure, date, capacity_total, blackout flag).
- `fare_rule` (route, service, vehicle_type, amount, currency, `effective_from`, `effective_to`, version, created_by, change reason, priority; rows are never updated in place, a new version supersedes the old) · `driver_rate` (route, vehicle_type, default driver cost, effective_from/to, version, created_by) · `fee_rule` (service fee, flat/percent, applies_to) · `policy` (cancellation/change rules, versioned) · `special_request_option`.

**Customers and bookings**
- `customer` (name, phone E.164, email, language, verified flags, deleted_at/anonymised_at).
- `booking` (reference, customer, status, payment_status, source: `app|pwa|ops-phone|ops-chat|…`, utm/referrer, language, round_trip flag, contact snapshot, notes_customer, notes_internal, pickup/drop-off copied, policy_version, checklist_version + acknowledged_at, created/confirmed/cancelled timestamps, hold_expires_at, idempotency key).
- `booking_leg` (direction outbound/return, route, slot/departure, date/time, service, vehicle_type, pickup location/custom address + zone, drop-off likewise, pax, luggage, special requests, notes_for_driver).
- `passenger` (booking, name, is_lead, phone/email for lead only).
- `price_line` (booking, leg, kind: fare|fee|tax|discount|adjustment, label, amount, basis, rule ids) — **immutable snapshot**.
- `booking_event` (booking, type, from, to, actor, note, at).
- `payment` (booking, kind payment|refund, method, amount, currency, reference, status, recorded_by, at).

**Drivers and dispatch**
- `driver` (name, phone, languages, status, notes) · `vehicle` (driver, type, plate, seats, docs) · `driver_document` (type, private file key, expiry, verified_by).
- `assignment` (booking leg, driver, vehicle, assigned_by, assigned_at, informed_via, acknowledged_at, status; phase 2: accepted/declined/started/completed timestamps) · `driver_cost` (assignment, amount, currency, paid flag).
- `driver_application` (applicant details, vehicle details, uploads, status, review notes, reviewer, decision at, resulting driver id).

**Content and settings**
- `content_item` (type: faq|checklist_item|policy_text|banner|popular_route|trust_block|page_section, key, translations jsonb, version, status draft|published, legal_reviewed, valid dates) · `email_template` (event, language, subject/body, version).
- `setting` (key, value jsonb) for contacts/hours/SLA/hold times/ops chat id.

**Platform**
- `admin_user` (email, password hash, 2FA secret, status) · `role`/`permission`/`admin_user_role` · `audit_log` (who, what, entity, before/after summary, ip, at).
- `outbox_message` (channel, to, template, payload, status, attempts) · `otp` (contact, code hash, expiry, attempts) · `quote` (inputs hash, price lines, expires) · `idempotency_key` · `analytics_event` (optional, server side) · `upload` (private object key, owner, status).

## Constraints and indexes to get right
- Unique: booking reference; customer phone (per verified identity); fare rule overlap prevention; availability (route, slot, date, type).
- Capacity checks under a row lock; holds counted in capacity until expiry.
- Foreign keys everywhere; no cascading deletes on bookings/payments; soft-delete + anonymisation for customers.
- Indexes for inbox queries: (status, created_at), (departure date, status), (customer), (reference), (payment_status).
- All timestamps `timestamptz` (UTC). Money stored as integer minor units + currency.

## Seed for pilot
Cities (Phnom Penh, Ho Chi Minh City), both route directions, vehicle types, services, slots, fares, pickup points, zones, FAQ/checklist content, policy v1, settings, a super admin user. Values come from [../requirements/08-business-inputs.md](../requirements/08-business-inputs.md).
