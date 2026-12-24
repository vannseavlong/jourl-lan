# Product overview

Status: draft v1 · 2026-10-29 · items marked **[Confirm]** need a business answer (collected in [08-business-inputs.md](08-business-inputs.md)).

## What we are building
A cross-border car transportation booking product for **Cambodia ↔ Vietnam** (routes from all 25 Cambodian cities and provinces; see [08-business-inputs.md](08-business-inputs.md) B1 and F). Travellers book a private car/SUV or a shared shuttle in a few taps on their phone. Behind the scenes, the first phase is run by our operations team by hand; the product makes that fast and, later, automates it.

Name: **CN12 VIP** ([08-business-inputs.md](08-business-inputs.md) A1); logo and rules in [../brand/README.md](../brand/README.md). Visual identity: forest green, ivory, amber accents. Domain and trademark are still **[Confirm]**.

## Goal of phase 1
**Get real bookings from real customers, and make it friendly enough that they book again.** Everything else (driver portal, online payment, marketing tools, finance depth) is built only when real use shows it is needed. See [07-roadmap-phases.md](07-roadmap-phases.md).

## Surfaces

| Surface | For | Tech (see [../architecture/01-tech-stack.md](../architecture/01-tech-stack.md)) | Phase |
|---|---|---|---|
| Customer **PWA** (booking on the web) | Travellers | Flutter Web, same code as the app | 1 (launch first) |
| Customer **mobile app** (iOS, Android) | Travellers | Flutter | 1 built, store release after PWA pilot |
| **Landing website** | Public, prospective drivers | Next.js (SEO) | 1 |
| **Admin portal** | Operations, admin, finance, content | React | 1 (core), grows each phase |
| **Driver portal** | Drivers/partners | Same admin app, `driver` role | 2 (phase 1 is manual) |
| **Backend API** | All of the above | NestJS + PostgreSQL | 1 |

One backend, **separate route groups per audience**: `user`, `admin`, `driver` (plus anonymous `public` content). Details: [../api/00-api-overview.md](../api/00-api-overview.md).

## Who uses it
- **Traveller (primary):** tourist, expat or business traveller on Phnom Penh ↔ HCMC. English-first, mobile, wants a clear price and trust.
- **Local traveller:** Khmer or Vietnamese families and diaspora. Prefers local language, may use Telegram or phone, may pay cash.
- **Operations agent:** confirms requests, assigns drivers, talks to customers.
- **Admin / owner:** sets routes, fares and content; watches bookings, money and growth.
- **Driver / partner:** licensed driver with a vehicle; wants clear pickup info and steady bookings.

## Principles
1. **Real bookings first.** Polished front, manual back. Automate only what hurts repeatedly.
2. **One booking truth.** Every booking, including ones taken by phone or chat, is created in the system (operations can create a booking on a customer's behalf).
3. **Honest by default.** The fare shown is the fare charged. We never state border or visa rules as fact. A booking is never shown as "confirmed" before it is.
4. **Separate audiences.** User, admin and driver have separate routes, tokens and data shapes.
5. **Config over code.** Routes, fares, time slots, policies, FAQ and checklist text are edited in the admin portal.
6. **One design system.** Tokens defined once ([../architecture/04-frontend.md](../architecture/04-frontend.md)), used by app, PWA, landing and admin.

## Phase 1 success measures (targets are **[Confirm]**)
- Bookings per week and week-on-week growth.
- Funnel: search → vehicle selected → request submitted (drop-off per step).
- Time from request to confirmation (ops speed).
- Share of requests confirmed; share cancelled.
- Repeat bookings and customer-reported satisfaction after the trip.
- Drivers onboarded through the landing form.

## Glossary
- **Route:** an origin–destination pair, e.g. Phnom Penh → Ho Chi Minh City. Each direction is its own route.
- **Service:** *private* (whole vehicle for one party) or *shared* (seats on a scheduled departure).
- **Fare basis:** `per vehicle` (private) or `per seat` (shared).
- **Time slot / departure:** a bookable departure time on a route.
- **Booking request:** what the customer submits; becomes a **confirmed booking** when operations accepts it.
- **Pickup point:** a designated meeting place. **Service zone:** an area where custom addresses are accepted.
- **Driver brief:** the text/print-out with everything a driver needs for one trip.
- **Ops:** the internal operations team.

## Launch prerequisites outside engineering
These block a public launch regardless of software and are tracked in [08-business-inputs.md](08-business-inputs.md): cross-border transport licences and insurance for the operating partners; confirmed driver/vehicle supply on the first route; terms, privacy and cancellation text reviewed locally; a way to take payment manually (bank account / KHQR / cash to driver); a staffed support channel and hours.

## Assumptions (change = update this file)
- Drivers are partners/contractors (not employees) paid per trip; customer prices and driver rates are negotiated and change over time, so both are editable (decided).
- Fares are in **USD** in phase 1. **[Confirm]**
- The team is one owner plus AI agents; everything is sized for that (decided). Languages: English, Khmer, Vietnamese at launch (decided).
- Cambodia and Vietnam are both UTC+7; all times shown in local time, stored in UTC.
- No passport numbers are collected by us. Border documents are the traveller's responsibility; we only remind them.
