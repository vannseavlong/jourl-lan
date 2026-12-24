# Backlog — phase 2 and 3 (not scheduled)

- **ID:** T-0001

Captured from `Docs/requirements/07-roadmap-phases.md`. Not ready to start; each item becomes a task file in `2-todo/` (via the `task-planner` skill) when phase 1 shows it is needed. Tiers are first guesses.

## Phase 2 — reduce manual work, add money tools
| Item | Repo(s) | Tier | Notes |
|---|---|---|---|
| Driver portal: login, upcoming trips, accept/decline, start/complete | API, Web | T3 | Same admin app, role `driver`; `/v1/driver/*` already reserved |
| Driver announcements + read receipts | API, Web | T2 | Admin publishes, driver reads |
| Driver documents, expiry reminders, earnings statement | API, Web | T3 | Personal data |
| Online payment (local gateway/KHQR), webhooks, refunds, reconciliation | API, App, Web | T3 | Choose gateway first; no card data on our servers |
| Customer accounts, saved passengers, preferences | API, App | T3 | Builds on OTP identity |
| SMS / Telegram / WhatsApp customer notifications; app push | API, App | T2 | New channels on the notification port |
| Driver payouts and settlements, invoices, richer finance reports | API, Web | T3 | Money |
| Promo codes, campaigns, referral, source performance | API, App, Web | T3 | Price math |
| Translation workflow tooling (missing-translation report, review status per language) beyond phase 1 basics | all | T1 | Khmer, Vietnamese and English themselves are phase 1 |
| Ratings and post-trip feedback | API, App, Web | T2 | |
| Support ticketing / complaint tracking | API, Web | T2 | |
| Delay/incident broadcast to affected customers | API, Web | T2 | |
| Blog/guides on landing, reviews widget | Web | T1 | SEO growth |
| Operations board with live driver responses | Web | T2 | Needs driver portal |

## Phase 3 — growth and scale
| Item | Notes |
|---|---|
| More routes, cities, border crossings; multi-country config | Data-driven catalog already supports it |
| Dynamic pricing and demand rules | Pricing engine rules |
| Agents / B2B / corporate accounts | New audience, new route group |
| Loyalty and credits | Money |
| Live trip tracking | Driver app/portal capability |
| Attribution and cohort analytics; marketing dashboards | Warehouse/BI possible |
| Accounting export / integration | Depends on accountant tooling |
| Extract modules from the monolith if load requires | Only with evidence |
