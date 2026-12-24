# Business inputs needed

Status: draft v1 · 2026-10-29. Only the business can answer these. Each has a recommended default so engineering can start on configurable values; mark the answer here when decided (this is the single home for these values).

## A. Blocks building (decide soon)

| # | Question | Recommended default | Answer |
|---|---|---|---|
| A1 | Product name, domain, brand ownership | Keep "Quiet Journey" until final; buy domain now | **Decided 2026-10-30:** the app/product name is **CN12 VIP**; this replaces KOCHAR (decided 2026-10-29; Khmer name គោចរ no longer used) and "Quiet Journey" stays retired. Contact channels in section F. Docs use the new name; brand files, the `KC-` booking reference prefix and app code are not renamed yet. Domain and trademark checks still open (see D and E) |
| A2 | Is the backend a repo we own and write (vs. another team's)? | We own it: repo `backend-api`, writable | **Decided 2026-10-29:** ours; the project is brand new |
| A3 | Launch languages | English, Khmer, Vietnamese | **Decided 2026-10-29:** all three at launch, built multi-language from the start. Needs native review of Khmer and Vietnamese text (see D) |
| A4 | Phase 1 payment model | Request → manual confirmation → pay by bank transfer/KHQR/driver; no card | |
| A5 | Customer identity | Guest booking; phone OTP only to see My Trips | |
| A6 | Customer notifications in phase 1 | Email + on-screen; ops Telegram group for staff | |
| A7 | OTP delivery provider/cost | SMS OTP with email OTP fallback | |
| A8 | Independent partner drivers or own fleet? Payout style | Partners, fixed amount per trip recorded by ops | **Decided 2026-10-29 (direction):** prices and driver rates are negotiated with drivers and change over time, so both are editable data (see business rules §3 and §3a) |
| A9 | Hosting provider and region | Managed cloud, Singapore region, Cloudflare in front | |
| A10 | Team and capacity | One owner + AI agents; max 3 agents in parallel | **Decided 2026-10-29:** plan sized for this (see master plan "Capacity") |

## B. Operational values (needed before pilot, editable in admin)

| # | Item | Demo value in design |
|---|---|---|
| B1 | First routes and directions | **Decided 2026-10-30:** (1) Moc Bai border → Ho Chi Minh City, Nha Trang, Da Nang, priced on the flyer (F3). (2) Phnom Penh is paired with each of the other 24 Cambodian provinces, in both directions (F2), with placeholder fares until the drivers agree real ones (F4). Replaces the Phnom Penh ↔ Ho Chi Minh City demo |
| B2 | Vehicle types, capacities, luggage | **From the flyer 2026-10-30:** 4-seat SUV, 7-seat SUV, 7-seat minivan, Limousine VIP 9 seats; "all kinds of cars available" (clean, comfortable, air conditioned). Luggage limits and any shared shuttle are not on the flyer **[Confirm]** |
| B3 | Fares per route × vehicle × direction | **From the flyer 2026-10-30:** see F3 (USD per vehicle). Replaces the $75 / $95 / $14 demo values. Phnom Penh ↔ province fares are **placeholders** (F4) while the business negotiates with drivers. Return direction of the F3 routes: not given **[Confirm]** |
| B4 | Service fee and tax wording | $3 flat; VAT included |
| B5 | Time slots and typical duration | Private 07:30/09:00/13:00; shared 08:00/13:00; ~6 h 30 |
| B6 | Pickup points and addresses | Riverside meeting point; Central Market; District 1 point |
| B7 | Service zones for custom addresses | Central Phnom Penh; HCMC D1, D3, Binh Thanh |
| B8 | Minimum notice, hold time, confirmation SLA | 12 h; 12 h; 2 h in hours |
| B9 | Cancellation/change policy | Free to 24 h; 50 % inside; no-show 100 % |
| B10 | Support channels and hours | **Channels decided 2026-10-30:** phone, Telegram and TikTok in F1. Hours still the "8:00–20:00" placeholder **[Confirm]** |
| B11 | Payment accounts (bank, KHQR) and who checks them | – |
| B12 | Ops staffing and out-of-hours handling | – |

## C. Legal and compliance (blocks public launch)

| # | Item |
|---|---|
| C1 | Operating partners hold the cross-border transport licences and insurance required in both countries |
| C2 | Terms of service, privacy policy, cancellation policy reviewed locally (English + local languages) |
| C3 | Wording for border/visa guidance approved ("check official sources") |
| C4 | Data-protection obligations for storing traveller and driver data (Cambodia, Vietnam) |
| C5 | Driver agreement template and onboarding requirements |
| C6 | Accounting/tax treatment of the service fee and driver payouts |

## D. Brand and content
Licensed or own photography (replace AI placeholders), logo files, tone of voice, copy for FAQ/checklist/route pages (drafts can be produced; business approves), legal-reviewed flags.

**Translations (English, Khmer, Vietnamese).** We draft all UI strings and content; **a native Khmer speaker and a native Vietnamese speaker must review** before launch (name the reviewers **[Confirm]**). Legal, border and payment wording is reviewed by a person, never left to machine translation. Khmer needs a Khmer font and more line height (see [../architecture/04-frontend.md](../architecture/04-frontend.md)).

## E. Accounts to open (lead time)
Apple Developer and Google Play accounts; email-sending domain verification; SMS/OTP provider; Telegram bot; analytics workspace; error-monitoring workspace; hosting/Cloudflare accounts; (phase 2) payment gateway merchant account.

## F. CN12 VIP business details (from the business, 2026-10-30)
Source: the business's taxi-service flyer ("Taxi Service Cambodia – Vietnam": *Safe · Comfortable · Reasonable price*) and the owner's message. All fares are **configuration**, edited through the fare process in [02-business-rules.md](02-business-rules.md) §3a.

### F1. Contact channels
| Channel | Value |
|---|---|
| App / product name | CN12 VIP |
| Phone (calls) | 071 654 9397, as on the flyer; any format may be used (international form +855 71 654 9397) |
| Telegram | https://t.me/cn12vip (**confirmed** by the owner 2026-10-30; the flyer's QR handle @CN12VIPKHVN is not used) |
| TikTok | https://www.tiktok.com/@cn12.vip |

### F2. Cambodian cities and provinces served (25)
Phnom Penh plus 24 provinces: Banteay Meanchey · Battambang · Kampong Cham · Kampong Chhnang · Kampong Speu · Kampong Thom · Kampot · Kandal · Kep · Koh Kong · Kratie · Mondulkiri · Oddar Meanchey · Pailin · Preah Sihanouk · Preah Vihear · Prey Veng · Pursat · Ratanakiri · Siem Reap · Stung Treng · Svay Rieng · Takeo · Tboung Khmum.

All 25 are cities in the catalog. **Each province is paired with Phnom Penh** (decided 2026-10-30): 24 routes, each bookable in both directions (Phnom Penh → province and province → Phnom Penh). Provinces are not paired with each other, and not yet with Vietnamese cities other than the three in F3. Moc Bai border (Svay Rieng side) is the only border crossing named so far.

### F3. Fares on the flyer (USD, per vehicle, one way)
| From | To | 4-seat SUV | 7-seat SUV | 7-seat minivan | Limousine VIP 9 seats |
|---|---|---|---|---|---|
| Moc Bai border | Ho Chi Minh City | $60 | $60 | $70 | $120 |
| Moc Bai border | Nha Trang | $350 | $375 | $450 | not offered |
| Moc Bai border | Da Nang | $515 | $535 | $520 | not offered |

Da Nang: the 7-seat SUV ($535) costs more than the 7-seat minivan ($520). Owner decision 2026-10-30: **keep as printed on the flyer for now**. **[Confirm]** Not yet confirmed by the business: whether prices include the booking fee, tax or tolls, which direction they apply to, luggage limits and support hours.

### F4. Placeholder fares, Phnom Penh ↔ province (not real prices)
**PLACEHOLDER, 2026-10-30.** The business is still negotiating with drivers, and the owner said to use made-up prices for now. These were generated from rough road distance from Phnom Penh (about $0.25 per km plus $10, rounded to $5; 7-seat SUV = 4-seat + $5; minivan about 1.2 × 4-seat). They are for the static app, demos and admin seed data only. **Never publish them as real fares.** The same price applies in both directions. Limousine VIP is not priced yet. Replace each row through the fare-version process ([02-business-rules.md](02-business-rules.md) §3a) once drivers agree.

| Province | Approx. km from Phnom Penh | 4-seat SUV | 7-seat SUV | 7-seat minivan |
|---|---|---|---|---|
| Kandal | ~30 | $20 | $25 | $30 |
| Kampong Speu | ~50 | $20 | $25 | $30 |
| Takeo | ~80 | $30 | $35 | $40 |
| Kampong Chhnang | ~90 | $30 | $35 | $40 |
| Prey Veng | ~90 | $30 | $35 | $40 |
| Kampong Cham | ~120 | $40 | $45 | $50 |
| Svay Rieng | ~120 | $40 | $45 | $50 |
| Tboung Khmum | ~140 | $45 | $50 | $55 |
| Kampot | ~150 | $50 | $55 | $60 |
| Kampong Thom | ~150 | $50 | $55 | $60 |
| Kep | ~170 | $50 | $55 | $60 |
| Pursat | ~185 | $55 | $60 | $65 |
| Preah Sihanouk | ~230 | $70 | $75 | $85 |
| Preah Vihear | ~290 | $80 | $85 | $95 |
| Battambang | ~290 | $80 | $85 | $95 |
| Koh Kong | ~300 | $85 | $90 | $100 |
| Siem Reap | ~315 | $90 | $95 | $110 |
| Kratie | ~340 | $95 | $100 | $115 |
| Mondulkiri | ~380 | $105 | $110 | $125 |
| Pailin | ~400 | $110 | $115 | $130 |
| Banteay Meanchey | ~410 | $110 | $115 | $130 |
| Oddar Meanchey | ~440 | $120 | $125 | $145 |
| Stung Treng | ~450 | $120 | $125 | $145 |
| Ratanakiri | ~590 | $160 | $165 | $190 |
