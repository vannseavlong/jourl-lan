# System overview

Status: draft v1 · 2026-10-29. How the pieces fit. Choices and alternatives: [01-tech-stack.md](01-tech-stack.md). Requirements: [../requirements/](../requirements/).

## Components

```mermaid
flowchart LR
  subgraph Clients
    APP[Flutter mobile app<br/>iOS · Android]
    PWA[Flutter PWA<br/>same code, web target]
    LAND[Landing website<br/>Next.js]
    ADM[Admin portal<br/>React SPA]
    DRV[Driver portal<br/>same SPA, driver role - P2]
  end
  CDN[Cloudflare CDN · WAF · bot challenge]
  subgraph Backend[Backend - modular monolith, one deployable]
    GU[/user routes/]
    GA[/admin routes/]
    GD[/driver routes - P2/]
    GP[/public routes/]
    DOM[Domain modules<br/>catalog · pricing · inventory · booking<br/>customer · driver · dispatch · payments<br/>content · notifications · applications · reporting · audit]
    JOBS[Background jobs<br/>emails · reminders · hold expiry]
  end
  DB[(PostgreSQL)]
  OBJ[(Object storage<br/>private docs + public media)]
  APP --> CDN
  PWA --> CDN
  LAND --> CDN
  ADM --> CDN
  DRV --> CDN
  CDN --> GU & GA & GD & GP
  GU & GA & GD & GP --> DOM
  DOM --> DB
  DOM --> OBJ
  JOBS --> DOM
  DOM -.-> EMAIL[Email provider]
  DOM -.-> SMS[SMS/OTP provider]
  DOM -.-> TG[Telegram bot - ops alerts]
  DOM -.-> PAY[Payment gateway - P2]
  Clients -.-> ANA[Analytics + error monitoring]
```

## Repositories (each its own git history, siblings under `jourl-lan/`)

| Folder | Content | Task prefix |
|---|---|---|
| `backend-api/` | NestJS API, jobs, DB migrations, OpenAPI export | `API` |
| `customer-app/` | Flutter: mobile app + PWA | `App` |
| `admin-web/` | React admin + (P2) driver portal | `Web` |
| `landing-web/` | Next.js marketing site | `Web` |

Contract (OpenAPI) lives in `Docs/api/` and is the source for generated clients (Dart, TypeScript). Design tokens are defined in [04-frontend.md](04-frontend.md). Workspace rules: root `AGENTS.md`, `Tasks/README.md`.

## Key architecture decisions
1. **Modular monolith, separate route groups per audience** (`user`, `admin`, `driver`, plus anonymous `public`). Separate controllers, DTOs, auth guards and token audiences; shared domain services. One deployable keeps phase 1 simple; modules have clear boundaries so they can be split later.
2. **Contract first.** The phase 1 OpenAPI spec is written before implementation so app, admin and landing can build against a mock server in parallel.
3. **One pricing and capacity engine.** App search, booking creation, ops-created bookings and admin previews all call the same domain services. No client computes prices.
4. **Immutable booking snapshot.** A booking stores the price lines, policy version, checklist version and fare rules used, so later catalog edits never change history.
5. **Event log for every booking change** plus a global audit log for admin writes.
6. **Config over code:** routes, fares, slots, zones, policies, content and templates are data edited in admin.
7. **Provider ports:** email, SMS/OTP, notification channel, payment, storage and analytics sit behind interfaces so providers can be swapped and phase 2 channels added without touching booking logic.
8. **Time:** UTC in the database, Asia/Phnom_Penh for display and business rules (both countries are UTC+7).
9. **Money:** integer minor units + currency code; never floats.
10. **Privacy by design:** no passport data; driver documents in private storage with short-lived signed URLs; PII not in logs or analytics.

## Main runtime flows

**Booking request (user)**
```mermaid
sequenceDiagram
  participant C as Customer (PWA/app)
  participant API as API user routes
  participant D as Domain (pricing, inventory, booking)
  participant Q as Jobs
  participant O as Ops (admin + Telegram)
  C->>API: GET search (route, date, pax, luggage)
  API->>D: availability + quotes
  D-->>C: options with quote_id (15 min)
  C->>API: POST bookings (quote_id, passengers, pickup, checklist ack) + Idempotency-Key
  API->>D: re-price, check capacity, hold, create booking (requested)
  D-->>C: booking reference + pending status
  D->>Q: enqueue emails + ops alert
  Q-->>O: Telegram + admin inbox
  O->>API: admin confirm + assign driver
  API->>D: status confirmed, e-ticket email
```

**Driver application (public → admin):** landing form → `POST /public/driver-applications` (+ signed upload URLs) → stored `submitted` → admin queue → approve → driver record.

## Non-functional targets (phase 1)
- Availability: business hours critical; target 99.5 % monthly **[Confirm]**; graceful "try again" in clients.
- API p95 < 400 ms for search/quote; booking create < 1 s.
- Backups: daily + point-in-time recovery; restore tested before pilot.
- Observability: structured logs, error tracking, uptime checks, alerts for failed jobs/emails and for requests awaiting confirmation.
- Security baseline: [05-infra-security.md](05-infra-security.md).
