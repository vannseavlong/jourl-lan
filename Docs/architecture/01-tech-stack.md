# Tech stack decisions

Status: draft v1 · 2026-10-29. "Fixed" = already decided by the product (Flutter app/PWA). Everything else is a **recommendation** to confirm; each row says why and what the main alternative is. Change a row here when a decision changes.

## Decisions

| Layer | Choice | Status | Why | Main alternative |
|---|---|---|---|---|
| Customer app + PWA | **Flutter** (mobile + web target) | Fixed | One codebase, one UI, as required | – |
| Flutter state/DI | Riverpod | Recommended | Testable, scales, works on web | Bloc |
| Flutter routing | go_router (path URL strategy) | Recommended | Deep links and web URLs | auto_route |
| Flutter networking | dio + client generated from OpenAPI | Recommended | Contract-driven, typed | hand-written http |
| Flutter models | freezed + json_serializable | Recommended | Immutable, typed | built_value |
| Flutter i18n | ARB + `intl` | Recommended | Standard, 3 languages | easy_localization |
| Native UX and platform access | Adaptive UI (Cupertino on iOS, Material 3 on Android) + native interop (`ffigen`/`objective_c`, `jnigen`/`jni`) behind core interfaces; MethodChannel only as fallback | Recommended | Native feel without leaving the one-codebase app/PWA; see [06-customer-app-architecture.md](06-customer-app-architecture.md) | Separate SwiftUI/Compose apps, KMP |
| Landing website | **Next.js** (React, TypeScript, SSG/ISR), Tailwind | Recommended | SEO, speed, i18n routing, same React skills as admin | Astro |
| Admin / driver portal | **React + Vite + TypeScript**, TanStack Router/Query/Table, react-hook-form + zod, shadcn/ui + Tailwind | Recommended | Dense data UI, fast to build, one codebase for admin + driver role | Next.js app, Refine |
| Backend | **NestJS (TypeScript)** | Recommended | Modules/guards fit per-audience route groups; shared TS types knowledge with web | Laravel, Go |
| Database | **PostgreSQL** | Recommended | Relational bookings, transactions, constraints, JSONB for flexible config | MySQL |
| ORM/migrations | Prisma | Recommended | Productive, typed, migrations | Drizzle, TypeORM |
| Background jobs | **pg-boss** (Postgres queue) | Recommended | No extra service in phase 1 | BullMQ + Redis (add when volume needs) |
| Cache/rate limit | In-memory + DB first; Redis later | Recommended | Keep ops light | Redis from day 1 |
| API contract | **OpenAPI 3.1** in `Docs/api/` (contract-first); mock with Prism | Recommended | Parallel front-end work, generated clients | code-first only |
| Auth | Short-lived JWT access + refresh; separate issuer/keys per audience; argon2 passwords; TOTP 2FA for admin; phone/email OTP for customers | Recommended | Audience isolation | session cookies for admin |
| File storage | S3-compatible object storage (private bucket for driver docs, public bucket/CDN for media) | Recommended | Signed URLs, cheap | DB blobs (no) |
| Email | Transactional provider (SES / Postmark / Resend) | Open | Deliverability, templates | self-host SMTP (no) |
| SMS / OTP | Provider that delivers well in Cambodia and Vietnam | Open | OTP reliability varies by carrier | Firebase Auth phone |
| Ops alerts | Telegram bot to a staff group | Recommended | Where ops already work | email only |
| Maps | No SDK in phase 1; store lat/lng + "Open in Maps" links | Recommended | Zero cost/complexity | Google Maps SDK later |
| Payments | None in phase 1 (manual); phase 2 local gateway/KHQR | Open | Stripe does not serve Cambodian merchants; local options (e.g. ABA PayWay, Bakong KHQR) to evaluate | PayPal |
| Analytics | One product-analytics tool + UTM stored on bookings | Open | Funnel + marketing source | GA4 only |
| Errors/APM | Sentry (all apps + API) | Recommended | One tool across stack | – |
| Hosting | Cloudflare (DNS, CDN, WAF, Turnstile bot challenge); static apps on Cloudflare Pages/CDN; API container + managed Postgres in a **Singapore** region | Recommended | Latency to KH/VN, low ops | single VPS (cheaper, riskier) |
| CI/CD | GitHub Actions (or the repo host's CI) with per-repo pipelines | Recommended | Gates in `Tasks/PIPELINE.md` | – |
| Monorepo? | No: four repos | Decided by workspace | Matches `AGENTS.md` worktree model | pnpm/Nx monorepo |

## Why Flutter Web for the PWA (and its limits)
Fits the "same UI, one code" requirement. Known limits and how we handle them:
- **SEO is poor** → all public pages live on the Next.js landing site; the PWA is only for the booking flow.
- **Large first load** → measure and budget bundle size from day one; use the recommended web renderer/WASM build, lazy-load heavy screens, cache with the service worker, strong CDN caching.
- **URLs/back button** → path URL strategy and go_router so refresh and deep links work (`/search?from=…`).
- **iOS PWA limits** → web push only for installed home-screen apps; so phase 1 notifications are email, not push.
- **Platform differences** (camera/files/permissions) are minor in phase 1 (no camera, no maps SDK).

## Stack risks to watch
- Flutter Web performance on low-end Android phones (test early on real devices).
- SMS OTP deliverability and cost → email fallback.
- Single deployable becoming a bottleneck → module boundaries keep extraction possible.
- Provider lock-in → ports/adapters for email, SMS, payments, storage.

## Versions
Pin versions in each repo's lockfile and record Flutter/Node/PostgreSQL versions in that repo's `CLAUDE.md`. Choose current LTS/stable at scaffold time; do not upgrade majors mid-task.
