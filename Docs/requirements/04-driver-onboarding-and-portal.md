# Drivers: onboarding (phase 1) and portal (phase 2)

Status: draft v1 · 2026-10-29.

## Phase 1: manual dispatch, structured data
Drivers do **not** log in. Operations sends each driver the trip by phone/Telegram/WhatsApp using the **driver brief** generated in admin ([03-admin-portal.md](03-admin-portal.md)). The system still records everything a portal would need, so phase 2 plugs in without migrating data:

- A **driver record** (name, phone, languages, status, documents on file, notes) and **vehicle record** (type, plate, seats, photos, documents).
- A **driver assignment** on each confirmed booking (driver, vehicle, assigned by, assigned at, how informed, acknowledged yes/no — ops ticks acknowledgement manually).
- A **driver cost** per booking (what we pay), editable by ops/finance.

### Driver application (from the landing site)
Public form → admin review queue.

Fields (minimum): full name, phone (+ Telegram/WhatsApp handle), city, years driving, languages, vehicle type/make/year/seats, plate number, cross-border experience (yes/no + details), cross-border permit/insurance status, preferred routes, availability, consent to be contacted and to data processing. Uploads (optional at submit, required before approval): driving licence, vehicle registration, vehicle photos, insurance/permit.

Workflow: `submitted` → `in_review` → `needs_info` | `approved` | `rejected`. Approve creates a driver (+ vehicle) record, sends a welcome email; reject sends a polite email. Review notes are internal. Anti-spam (bot challenge, rate limit) is mandatory. Uploaded files are stored privately; staff open them through short-lived links.

## Phase 2: driver portal
Same web app as admin, role `driver`, mobile-friendly. **Share the admin login** and design system; drivers see only their own data.

| Feature | Notes |
|---|---|
| Login | Phone OTP or email+password **[Confirm]**; 2FA optional |
| Upcoming trips | List/detail: pickup point, time, customer name/phone, passengers/luggage, notes, amount to collect |
| Respond | Accept / decline / "I've seen it" → updates assignment; ops sees status live on the operations board |
| Trip actions | Start trip, mark completed (optionally arrival/delay note) |
| Announcements | Messages/notices from admin (policy changes, border updates), read receipts |
| Documents | Upload/renew licence, insurance; expiry reminders |
| Earnings | Trip list with driver cost, payout status, monthly statement |
| Profile | Contact, availability, vehicles |

Notifications for drivers in phase 2: Telegram/SMS first, web push as an extra (iOS web push only works for installed home-screen apps).

## Rules
- A driver can be assigned only if `active`, vehicle fits passengers/luggage, and not double-booked at the same time (warning, ops can override with a reason).
- Customer contact details are shown to a driver only for trips assigned to them and only from 24 h before to 24 h after the trip.
- Driver ratings, penalties and commission rules are **out of scope until phase 3**.

## Open points
- Drivers are independent partners paid per trip at negotiated, editable rates (decided; see business rules §3a).
- Is a driver contract/onboarding agreement required before approval? **[Confirm]**
