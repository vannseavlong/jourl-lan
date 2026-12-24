# Environments, delivery and security

Status: draft v1 · 2026-10-29. Providers are recommendations (see [01-tech-stack.md](01-tech-stack.md)).

## Environments

| Env | Purpose | Data | Notes |
|---|---|---|---|
| local | Developer machines | Seed data | docker compose for Postgres; mock API from OpenAPI for front-ends |
| staging | Integration, UAT, demos | Synthetic + seed | Mirrors production config; email goes to a sandbox inbox; separate Telegram test group |
| production | Real customers | Real | Backups, alerts, restricted access |

Domains (placeholders, **[Confirm]**): `<domain>` landing, `app.<domain>` PWA, `admin.<domain>` admin/driver portal, `api.<domain>` API, `media.<domain>` public assets. Staging uses `staging.` prefixes.

## CI/CD
Per repo: format → lint → typecheck → tests → build on every PR (gates G2–G4 in `Tasks/PIPELINE.md`). Merge to `main` deploys to staging automatically; production deploy is a manual approval with rollback (T3 release plan, gate G10). Database migrations run as a separate, reviewed step, backward compatible (expand → migrate → contract). Contract check: CI fails when the implemented API drifts from `Docs/api/` OpenAPI.

## Secrets and config
Secrets only in the host secret manager/CI secrets. `.env` files never committed or pasted. Each environment has its own keys (JWT keys per audience, email, SMS, Telegram, storage). Rotate on staff changes.

## Observability
Structured JSON logs with request id (no PII); Sentry for API, app/PWA, admin, landing; uptime checks on API health + PWA + landing; alerts: 5xx rate, failed jobs/outbox, requests awaiting confirmation past SLA, DB storage, certificate expiry. Product analytics events as defined in requirements.

## Backups and recovery
Managed Postgres with daily backups + point-in-time recovery; object storage versioning for driver documents; quarterly restore drill (first one before pilot). Target RPO ≤ 15 min, RTO ≤ 4 h **[Confirm]**.

## Security baseline
- **Transport and edge:** HTTPS only, HSTS, Cloudflare WAF, bot challenge on public forms and OTP requests, rate limits.
- **Auth:** audience-separated tokens; passwords hashed with argon2; admin 2FA; short access tokens + rotating refresh; OTP codes hashed, expiring, attempt-limited; lockout and alerts on brute force.
- **Authorization:** RBAC on every admin endpoint; ownership checks on every user endpoint; drivers limited to assigned trips; deny by default; tests for each role.
- **Data:** minimise PII; no passport data; PII encrypted at rest by the managed services; driver documents in private storage accessed through short-lived signed URLs; exports audit-logged; data deletion/anonymisation process; retention job.
- **Application:** input validation on all inputs; parameterised queries via ORM; output encoding; CSP and secure headers on all web apps; CORS allow-list per audience; dependency scanning; no secrets in logs.
- **Uploads:** type/size limits, malware scanning when available, random object keys, never served from the API domain.
- **Payments (phase 2):** no card data touches our servers; webhook signature verification and idempotency.
- **Reviews:** T3 tasks require the security-review gate (G6); a penetration/self-assessment pass before public launch.
- **Compliance:** privacy policy and terms match actual data use; consent captured for driver applications and marketing; local-law check for both countries **[Confirm]**.

## Cost-awareness (phase 1)
Start with the smallest managed setup that meets availability: one API instance (scalable), one managed Postgres, static hosting for three web apps, free tiers for analytics/monitoring where possible. Revisit after the pilot.

## Release and rollback
Staging soak → production behind feature flags where risky → monitor dashboards for the first hours → rollback by redeploying the previous artifact (DB migrations are backward compatible, so rollback does not require reverting them). PWA releases are versioned with an in-app update prompt; store app releases follow store review timelines.
