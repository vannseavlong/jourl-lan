# Roadmap and phases

Status: draft v1 · 2026-10-29. What is in each phase and the exit test for moving on. Task-level breakdown: `Tasks/_plans/Cross-product-master-plan.md` (single home for tasks).

## Phase 0 — Foundations (now)
Design for the customer experience is done (Figma). Documents, architecture and the task plan are written. Missing designs (admin, landing, error/OTP/cancel screens) are produced. Repos, environments, CI and the API contract are set up.
**Exit:** docs agreed, contract for phase 1 written, repos scaffolded, staging environment exists.

## Phase 1 — Launch and learn: real bookings
**Scope**
- Customer **PWA** with the full booking flow (request model, guest booking, phone-verified My Trips), Help, Profile basics.
- Customer **mobile app** built from the same code; store submission starts in parallel with the PWA pilot.
- **Backend:** user/admin/public route groups; catalog, search, quotes, bookings, notifications (email + ops Telegram), content, driver applications, auth, audit.
- **Admin portal:** dashboard, bookings (inbox, confirm, assign, driver brief, payments), catalog, customers, drivers/vehicles + applications, content, finance-lite, marketing-lite (source report), settings, users/roles/audit.
- **Landing website:** home, route pages, how it works, FAQ, contact, legal, become-a-driver form.
- **Operations:** manual dispatch per [06-operations-phase1.md](06-operations-phase1.md).

**Cut lines inside phase 1 (one owner + AI agents):**
- **Pilot (must be done before the first real bookings):** everything above except the items below.
- **Pilot+ (right after the first real bookings, before paid marketing):** native store releases, admin Customers list, finance/marketing *reports* beyond the payments ledger and CSV exports, route pages beyond the first route's two directions, richer dashboard widgets.

**Out of phase 1:** driver portal, online payment gateway, promo codes, driver payouts, push/SMS/WhatsApp to customers, saved passengers, live tracking, multi-route marketing tools, ratings.

**Pilot gate (before public marketing):** end-to-end test of 10+ real or staged bookings on the first route; ops can confirm a request in < 3 minutes of admin work; zero price mismatches between app and admin; legal text approved; support hours staffed.
**Exit (to phase 2):** repeated real bookings, ops pain list identifies what to automate first, store apps live or in review.

## Phase 2 — Reduce manual work and add money tools
- **Driver portal** (login, trips, accept/decline, announcements, documents, earnings).
- **Online payments** (local gateway/KHQR + webhooks, refunds), payment reconciliation.
- **Customer accounts** (saved passengers, preferences), notifications by SMS/Telegram/WhatsApp, push (app).
- **Finance:** driver payouts/settlements, invoices, richer reports.
- **Marketing:** promo codes, campaigns, referral, source performance.
- Ratings/feedback; support ticketing; broadcast tool for delays. (English, Khmer and Vietnamese are already in phase 1.)

## Phase 3 — Growth and scale
Multi-route and multi-country expansion (more cities, border crossings), dynamic pricing, agents/B2B and corporate accounts, loyalty, live tracking, advanced analytics/attribution, accounting export, service split (extract modules) if load requires.

## Release strategy
- **PWA first** (no store review), then iOS/Android stores once the pilot is stable. App-store review lead time (Apple/Google accounts, privacy forms, in-app account deletion) is started early. **[Confirm]**
- **Staging → production** with feature flags for risky changes; small releases; tier-based gates ([../../Tasks/PIPELINE.md](../../Tasks/PIPELINE.md)).
