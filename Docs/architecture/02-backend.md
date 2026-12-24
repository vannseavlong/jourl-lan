# Backend architecture

Status: draft v1 · 2026-10-29. Repo `backend-api/` (NestJS + PostgreSQL). Data shapes: [03-data-model.md](03-data-model.md). Endpoint list: [../api/00-api-overview.md](../api/00-api-overview.md).

## Route groups (separate audiences)

| Prefix | Audience | Auth | Phase |
|---|---|---|---|
| `/v1/public/*` | Anyone (landing site, app before booking) | none, rate-limited, bot-challenged writes | 1 |
| `/v1/user/*` | Customers (guest or verified) | customer token (`aud=user`) or booking-scoped token | 1 |
| `/v1/admin/*` | Staff | admin token (`aud=admin`), RBAC + 2FA | 1 |
| `/v1/driver/*` | Drivers | driver token (`aud=driver`) | 2 (route group exists, empty, in phase 1) |

Rules:
- Each group has its **own controllers, DTOs and OpenAPI document tag**. A controller never serves two audiences.
- **Domain services are shared**, controllers only translate and authorize. Admin DTOs may show more (internal notes, costs); user DTOs never include internal fields.
- Tokens use separate signing keys/issuers and an `aud` claim; guards reject other audiences.
- Authorization: customers see only their bookings (by customer id, or booking reference + verified phone/email token); admins by permission; drivers only assigned trips (phase 2).

## Module layout

```
src/
  common/        config, errors (problem+json), logging, validation, idempotency, rate limit, pagination
  auth/          admin login+2FA, customer OTP, token issuance, guards
  catalog/       cities, locations, zones, routes, services, vehicle types, slots
  pricing/       fare rules, quotes, price snapshot (single price engine)
  inventory/     availability, holds, expiry, blackout dates
  booking/       create, state machine, events, cancel/change, reference generator, policy
  customer/      customers, contact verification, data deletion
  driver/        drivers, vehicles, assignments, applications (intake + review)
  payments/      manual ledger now; gateway port later
  content/       FAQ, checklist (versioned), policies, banners, templates, translations
  notifications/ outbox, templates, channels (email, telegram; sms/push later)
  reporting/     dashboard queries, exports, marketing source report
  admin-users/   staff, roles, permissions, audit log
  settings/      business settings (hours, SLA, policy refs, fees)
  http/          user/ admin/ driver/ public/  controllers + DTOs per audience
  jobs/          scheduled + queued jobs
```

## Booking creation (the critical transaction)
1. Validate input; verify quote (`quote_id`) or recompute from inputs; reject if price changed → return new quote.
2. In **one DB transaction**: lock inventory rows (route × slot × vehicle type, or departure seats), check capacity, create booking + passengers + price snapshot + event, create hold.
3. After commit: enqueue outbox messages (customer email, ops alert). No external calls inside the transaction.
4. **Idempotency:** `Idempotency-Key` header (24 h) so double taps/retries return the same booking.
5. Return reference, status, summary, SLA text.

Admin confirmation: transaction checks capacity again (override requires permission + reason), sets status, assignment, writes event, enqueues e-ticket email.

## Background jobs
Outbox sender (retry with backoff, dead-letter alert), hold expiry, 24 h reminders, unconfirmed-request overdue alerts, nightly cleanup (expired OTPs/quotes, retention), report snapshots. Failed jobs alert ops.

## Cross-cutting conventions
- **Errors:** RFC 7807 `application/problem+json` with stable `code` (e.g. `PRICE_CHANGED`, `NO_CAPACITY`, `OUT_OF_SERVICE_ZONE`, `QUOTE_EXPIRED`, `OTP_INVALID`); clients translate by code.
- **Validation:** DTO schemas (class-validator or zod) with the same rules published in OpenAPI.
- **Pagination:** cursor or `page/limit` with server-side filters; max page size enforced.
- **Versioning:** `/v1`; additive changes only; breaking → `/v2` plus deprecation window.
- **IDs:** UUID/ULID internally; human booking reference separate; never expose sequential ids.
- **Time/money:** ISO-8601 UTC; `{ amount: 9500, currency: "USD" }` minor units.
- **i18n:** content returned in requested language with fallback to English (`Accept-Language`/`lang`).
- **Logging:** structured, request id, no PII; audit for admin writes; booking event log is business data (not logs).
- **Rate limits:** per IP and per phone/email for OTP and public forms; stricter on login.
- **Config:** environment variables, validated at boot; secrets from the host's secret manager, never in the repo.
- **Tests:** unit for pricing/capacity/state machine (high coverage), integration with a real Postgres, contract tests against the OpenAPI spec, e2e for the booking path.

## Extension points (phase 2+)
Driver routes and portal data; payment gateway adapter with webhooks (signature checked, idempotent); SMS/WhatsApp/push channels on the notification port; promo/pricing rules in `pricing/`; reporting read replicas if needed.
