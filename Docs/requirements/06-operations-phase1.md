# Operations runbook — phase 1 (manual dispatch)

Status: draft v1 · 2026-10-29. How the team runs real bookings while the product is still manual behind the scenes. This is also the spec for what admin must make fast. Rules in [02-business-rules.md](02-business-rules.md).

## Daily flow

```mermaid
flowchart TD
  A[Customer submits request in app/PWA] --> B[Ops alert: Telegram group + admin inbox]
  A2[Customer messages/calls] --> A3[Ops creates booking in admin]
  B --> C{Can we serve it?}
  A3 --> C
  C -- no --> D[Decline with reason + alternatives] --> Z1[Email customer]
  C -- yes --> E[Find driver + vehicle]
  E --> F[Send driver brief via Telegram/WhatsApp/phone]
  F --> G[Driver acknowledges - ops ticks it]
  G --> H[Confirm booking in admin]
  H --> I[E-ticket email to customer, payment instructions if needed]
  I --> J[24 h reminder email; check unassigned trips]
  J --> K[Trip day: monitor, handle delays/border issues]
  K --> L[Mark completed, record payment and driver cost]
  L --> M[Ask for feedback]
```

## Responsibilities
| Step | Owner | Target |
|---|---|---|
| Watch request inbox during hours | Ops agent on duty | Acknowledge < 15 min **[Confirm]** |
| Confirm/decline | Ops | Within SLA (see business rules §10) |
| Driver assignment + brief | Ops | Before the 24 h reminder |
| Payment check | Ops → Finance | Same day as receipt/trip |
| Daily review | Ops lead | Tomorrow's departures all assigned |

## Edge cases ops must handle (admin must support each)
- **Customer changes pickup/time:** change request → ops edits booking → customer notified.
- **Cancellation inside the fee window:** apply policy, waive with reason if needed, record refund.
- **Driver cancels:** reassign; if impossible, cancel with apology and full refund.
- **Delay/border incident:** note on booking, message customer manually; later broadcast tool (P2).
- **Wrong or unreachable phone/email:** flag on booking; ops tries the other channel.
- **Duplicate bookings:** merge/cancel one (event log keeps both).
- **Out-of-hours requests:** auto-reply sets the expectation; first thing next morning inbox shows overdue.
- **Complaint or lost item:** internal note on booking and a follow-up task (ticketing is P2).

## What we measure weekly
Requests, confirmed %, declined/expired %, cancellations, confirmation time (median/p90), unassigned trips at 24 h, on-time pickups (manual flag), average rating (feedback), revenue and driver cost per trip.

## Tools used outside the product (phase 1)
Telegram/WhatsApp for drivers and some customers, phone, email. Customers messaging us outside the app are always converted into a booking in admin so the data stays in one place.

## Staffing and hours
Support/ops hours and escalation contact are **[Confirm]**; they are shown in the app (Help) and on the website from Settings.
