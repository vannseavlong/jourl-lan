# Business rules

Status: draft v1 · 2026-10-29. Single home for booking, pricing, capacity, cancellation and notification rules. Numbers marked **[Confirm]** are the demo values shown in the design and must be set by the business; all are **configuration**, not code.

## 1. Booking lifecycle

Two independent fields. The UI badge is derived from them.

```mermaid
stateDiagram-v2
  [*] --> requested: customer submits (or ops creates)
  requested --> confirmed: ops accepts (driver assigned or reserved)
  requested --> declined: ops cannot serve
  requested --> expired: not confirmed within hold time
  requested --> cancelled: customer cancels
  confirmed --> cancelled: customer/ops cancels (policy)
  confirmed --> in_progress: trip started (phase 2: driver portal)
  in_progress --> completed
  confirmed --> completed: ops marks done (phase 1)
  confirmed --> no_show: ops marks
```

`booking.status`: `requested`, `confirmed`, `in_progress` (P2), `completed`, `cancelled`, `declined`, `expired`, `no_show`.
`payment.status`: `unpaid`, `pending` (customer says paid / awaiting check), `paid`, `partially_paid`, `refund_pending`, `refunded`, `waived`.

| UI badge | When |
|---|---|
| Pending | status = `requested` |
| Confirmed | status = `confirmed` or `in_progress` |
| Completed | status = `completed` |
| Cancelled | status in `cancelled`, `declined`, `expired`, `no_show` (sub-label tells which) |

Every status/payment change is written to a **booking event log** (who, when, from→to, note). Customers never see internal notes.

## 2. Booking reference
Format `KC-####-LL` (e.g. `KC-4829-KH`), unique, non-sequential, ambiguous characters excluded (O/0, I/1). Shown on every screen/email. Lookup requires the reference **and** a second factor (phone/email verification).

## 3. Fares and quotes
- Fare is set per **route (direction) × service × vehicle type** with a **fare basis**: `per_vehicle` (private) or `per_seat` (shared). Optional date-range overrides (season/holiday) and time-slot surcharges.
- **Total** = Σ line items. Private: `fare × 1 vehicle` (the smallest suitable vehicle count; one vehicle in P1, split across vehicles is manual). Shared: `fare × seats`. Plus **booking & border service fee** (flat per booking, demo $3 **[Confirm]**). Taxes: **VAT included** in displayed prices **[Confirm]**.
- **Round trip** = outbound fare + return fare (each its own direction/date) + service fee **once**. Optional round-trip discount rule (off by default).
- Prices are integer minor units + currency (USD). Rounding to the cent, half-up, applied once at the end.
- **Quotes:** search returns a `quote_id` per option with expiry (15 min). Create-booking re-prices server-side from the quote inputs; if the price changed, the API returns a "price changed" error with the new quote. The booking stores an **immutable price snapshot** (line items, fee, tax note, policy version, fare rule ids).
- Real fares and vehicle types come from the business: [08-business-inputs.md](08-business-inputs.md) B2, B3 and F3. The earlier design demo values (Sedan $75, SUV $95, shuttle $14 per seat) are only placeholders in the static app. **[Confirm]**

### 3a. Prices are edited by the team, over time (decided)
Fares are negotiated with drivers and will change. So prices are **data with a change process**, never code:
- A fare change creates a **new fare version** with an `effective_from` date (now or future) and the editor; old versions stay for history and reports. No in-place overwrite.
- A change affects **new quotes only**. Existing bookings keep their price snapshot. Quotes already issued expire within 15 minutes.
- The admin shows a **price preview** (what the customer will see for a route/vehicle/date) before publishing, and a **change log** (who, when, old → new).
- **Per-booking price override** (discount/adjustment) by finance or super admin with a reason; it adds an `adjustment` price line, it does not edit history.
- **Driver cost is separate from customer price.** A default **driver rate** per route × vehicle type (editable, versioned the same way) pre-fills the trip's driver cost; ops can change it per trip. Margin = price − driver cost is visible to finance/super admin only.
- Optional: seasonal/holiday date-range overrides and slot surcharges use the same versioning.

## 4. Capacity and availability
- **Private:** each vehicle type has `max_passengers` and `max_luggage` (demo: sedan 3/2, SUV 6/4). Search only offers a type if passengers and luggage fit; otherwise it is hidden (or shown disabled with "Too small for 4 passengers"). Daily availability = vehicles available for route × type × slot (set by admin, with blackout dates) minus held/confirmed bookings.
- **Shared:** a departure has `seats_total`; luggage allowance is `1 bag per seat` by default (demo). A request **holds** its seats immediately.
- **Holds:** a `requested` booking holds capacity until confirmed, declined or **expired** (hold time **[Confirm]**, recommended 12 h; shorter when departure is near).
- **Minimum notice** before departure for requests **[Confirm]** (recommended 12 h; later = call us).
- **Sold out** is shown as unavailable, never hidden, when capacity is 0 for a published slot.

## 5. Time slots and estimates
Each route has **time slots** (demo: 07:30, 09:00, 13:00 private; 08:00, 13:00 shared) and a typical duration (demo ~6 h 30 including border). Arrival is always shown as an **estimate** ("~14:00 est."). Border processing is never promised.

## 6. Pickup, drop-off and service zones
- Designated **pickup points** per city (name, address, lat/lng for "Open in Maps", instructions).
- **Service zones** per city (list of districts/areas; demo: central Phnom Penh; HCMC districts 1, 3, Binh Thanh) where **custom addresses** are accepted. Outside a zone → error with designated points. No geocoding in phase 1; the check is zone selection + free-text address, reviewed by ops.
- Notes to driver are free text (max length), shown on the driver brief.

## 7. Passenger data
Lead passenger: name, phone (E.164), email. Other passengers: name only (optional). **We do not collect passport numbers, nationality or ID images.** The checklist acknowledgement (version + time) is stored per booking.

## 8. Change and cancellation (policy is configurable, versioned)
Demo rule **[Confirm]**: free change/cancel until **24 h** before departure (full refund); inside 24 h a **50 %** fee; no-show 100 %. Operations may waive or override with a reason (logged). The policy version in force at booking time is stored on the booking and shown at review.
- Customer actions: **cancel** (if policy allows online) and **request pickup/time change** (creates a task for ops; not instant).
- Phase 1 refunds are manual: ops records the refund and sets payment status.

## 9. Payment (phase 1: manual)
- Customer picks a **payment preference** at review: bank transfer, KHQR, or pay driver at pickup **[Confirm]**. No card data is collected.
- Ops confirms the booking, sends payment instructions if needed, and **records payments** in admin (amount, method, reference, who, when). Payment status updates the customer-visible summary.
- Phase 2: online payment through a local gateway/KHQR with webhooks; refunds via the same gateway.

## 10. Operations SLA
Confirmation target within a stated window during staffed hours **[Confirm]** (recommended: 2 h in hours, next morning out of hours). The customer sees the SLA on the Pending screen. Unconfirmed requests surface in the admin dashboard as overdue.

## 11. Notifications (phase 1 channels: email + ops alerts)

| Event | Customer | Ops/Admin |
|---|---|---|
| Booking requested | Email "request received" | Telegram group alert + admin badge |
| Booking confirmed | Email e-ticket (reference, pickup, driver brief summary) | – |
| Booking declined/expired | Email with alternatives/rebook link | – |
| Booking cancelled | Email receipt of cancellation | Telegram alert |
| Change requested | Email "we received your change request" | Telegram alert |
| Payment recorded/refunded | Email receipt | – |
| 24 h before departure | Email reminder | Unassigned-trip warning |
| Driver application received/decision | Email to applicant | Admin badge |

SMS/WhatsApp/Telegram to customers and push are phase 2 (provider choice **[Confirm]**). All templates are translatable and editable.

## 12. Data retention and privacy
- Minimum data only; booking and payment records kept as required by local accounting/tax rules **[Confirm with accountant]**.
- Driver application documents: private storage, deleted after rejection (default 30 days) or kept while the driver is active.
- Customer deletion request: personal data anonymised; booking financial records retained without identity.
- Analytics carries no personal data.
- Local data-protection rules (Cambodia, Vietnam) must be checked with counsel before launch **[Confirm]**.

## 13. Content that must never assert unverified facts
Visa, entry, border-procedure and licensing statements are limited to "check official sources" wording that legal has approved. Checklist items, FAQ and landing copy follow this rule (admin content has a "legal-reviewed" flag).
