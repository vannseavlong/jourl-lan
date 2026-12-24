# API overview (planned contract)

Status: **planned** · draft v1 · 2026-10-29. Nothing is implemented. This file lists route groups, conventions and the endpoint inventory. Exact request/response shapes are written in the OpenAPI file `Docs/api/openapi-p1.yaml` by task `API-contract-p1` (that file becomes the contract; update the status column below as endpoints go live). Architecture: [../architecture/02-backend.md](../architecture/02-backend.md).

## Conventions
- Base `https://api.<domain>/v1`. JSON. Dates ISO-8601 UTC; money `{amount: <minor units>, currency: "USD"}`.
- Language via `Accept-Language` (`en`, `km`, `vi`); fallback English.
- Errors: `application/problem+json` with `code`, `title`, `detail`, `fields[]`. Stable codes, translated by clients.
- Writes that create bookings require `Idempotency-Key`.
- Pagination: `limit` + `cursor` (admin tables may also offer `page`). Filters by query params.
- Auth header `Authorization: Bearer <token>`; token audience must match the route group.
- Rate limits and bot challenge on public writes and OTP.

## Route groups

| Group | Auth | Phase |
|---|---|---|
| `/public/*` | none | 1 |
| `/user/*` | guest booking token or verified customer token | 1 |
| `/admin/*` | admin token + permission | 1 |
| `/driver/*` | driver token | 2 |

## Endpoint inventory (status: planned)

### Public (landing site + app before booking)
| Method & path | Purpose | Phase |
|---|---|---|
| `GET /public/cities`, `/public/routes` | Active cities and routes | 1 |
| `GET /public/routes/{slug}` | Route page data (duration, "from" fare, pickup points) | 1 |
| `GET /public/content/{type}` | FAQ, trust block, popular routes, checklist, policies, banners (by language) | 1 |
| `GET /public/settings/contact` | Support channels and hours | 1 |
| `POST /public/contact` | Contact form → ops inbox | 1 |
| `POST /public/driver-applications` | Submit driver application | 1 |
| `POST /public/uploads/sign` | Signed upload URLs for application documents | 1 |

### User (customer app / PWA)
| Method & path | Purpose | Phase |
|---|---|---|
| `GET /user/search` | Options for route, dates, pax, luggage → availability + quotes | 1 |
| `GET /user/locations`, `/user/zones` | Pickup points and service zones for a city | 1 |
| `POST /user/quotes/refresh` | Re-quote for changed inputs (slot, pax, luggage, round trip) | 1 |
| `POST /user/bookings` | Create booking request | 1 |
| `GET /user/bookings/{ref}` | Booking detail (needs verification token) | 1 |
| `POST /user/bookings/{ref}/cancel` | Cancel under policy | 1 |
| `POST /user/bookings/{ref}/change-requests` | Ask for pickup/time/notes change | 1 |
| `POST /user/otp/request`, `/user/otp/verify` | Phone/email one-time code → customer token | 1 |
| `GET /user/me`, `PATCH /user/me` | Profile, language, preferences | 1 |
| `GET /user/me/bookings` | My trips (upcoming/past) | 1 |
| `DELETE /user/me` | Request deletion/anonymisation | 1 |
| `GET/POST/PATCH/DELETE /user/me/passengers` | Saved passengers | 2 |
| `POST /user/bookings/{ref}/payments/intent` | Start online payment | 2 |
| `POST /user/devices` | Register push token | 2 |
| `POST /user/bookings/{ref}/feedback` | Rate trip | 2 |

### Admin
| Area | Endpoints (summary) | Phase |
|---|---|---|
| Auth | login, 2FA verify/setup, refresh, logout, me | 1 |
| Dashboard | `GET /admin/dashboard/summary` | 1 |
| Bookings | list/filter/export, detail + events, create for customer, confirm, decline, cancel, edit, notes, assign driver/vehicle, driver brief, resend e-ticket | 1 |
| Payments | record payment/refund, list ledger | 1 |
| Catalog | CRUD cities, locations, zones, routes, services, vehicle types, slots, fare rules, fees, availability/blackouts, policies | 1 |
| Customers | list/detail/notes, deletion handling | 1 |
| Drivers & vehicles | CRUD, documents (signed URLs), driver cost | 1 |
| Driver applications | list, detail, request info, approve, reject | 1 |
| Content | CRUD + publish/preview for content items, templates, translations | 1 |
| Reports | revenue, bookings by source/route, funnel; CSV exports | 1 |
| Settings | business settings | 1 |
| Users & roles | admin users, roles, audit log | 1 |
| Promotions, campaigns, payouts, invoices | – | 2 |

### Driver (phase 2)
Auth (OTP/password), my trips + detail, respond (accept/decline/seen), start/complete, announcements + read receipts, documents upload, earnings, profile.

## Stable error codes (initial set)
`VALIDATION_FAILED`, `QUOTE_EXPIRED`, `PRICE_CHANGED`, `NO_CAPACITY`, `OUT_OF_SERVICE_ZONE`, `BELOW_MIN_NOTICE`, `CAPACITY_EXCEEDED_FOR_VEHICLE`, `OTP_INVALID`, `OTP_EXPIRED`, `OTP_RATE_LIMITED`, `BOOKING_NOT_FOUND`, `NOT_ALLOWED_FOR_STATUS`, `POLICY_DISALLOWS_ONLINE_CANCEL`, `IDEMPOTENCY_CONFLICT` (same key, different content), `ALREADY_DEPARTED`, `QUOTE_INVALID`, `UNAUTHENTICATED`, `FORBIDDEN`, `RATE_LIMITED`.

## Ownership of the contract
The contract is ours (we own the backend, decided: [../requirements/08-business-inputs.md](../requirements/08-business-inputs.md) A2). Changes follow: update the OpenAPI file in the same PR as the backend change; clients regenerate; breaking changes need a new version.
