# Customer app and PWA — requirements

Status: draft v1 · 2026-10-29. One Flutter codebase builds the iOS/Android app and the PWA; the UI is identical. Business rules live in [02-business-rules.md](02-business-rules.md) (do not copy them here).

**Design source:** Figma file `ctYWBeqyb6VGn0Apr5L0sO` (https://www.figma.com/design/ctYWBeqyb6VGn0Apr5L0sO). Original screens are on pages 02–04; the clickable prototype (connected copies) starts at node `26:2474` on page 05.

## Screens and where to find them

| # | Screen | Figma node | State frames (page 05) |
|---|---|---|---|
| 1 | Explore | `16:2` | Round trip `26:1013`, city sheet `26:1125`, date sheet (named "Explore — Date sheet open") |
| 2 | Search Results | `16:143` | Loading `26:1383`, empty `26:1449` |
| 3 | Vehicle Details | `16:363` | – |
| 4 | Pickup & Drop-off | `17:2` | Out of service area `26:1509` |
| 5 | Journey Details | `17:86` | Round trip `17:192` |
| 6 | Passenger Information | `17:319` | Validation + keyboard `24:835` |
| 7 | Cross-Border Checklist | `19:219` | Not acknowledged `19:296` |
| 8 | Booking Review & Payment | `19:366` | – |
| 9 | Booking Confirmation | `19:558` | Pending `19:632` |
| 10 | My Trips | `22:2` | Empty `24:971` |
| 11 | Trip Details | `22:162` | – |
| 12 | Help / Profile | `22:309` / `22:402` | – |

Components and tokens are on page 01 of the same file.

## Main flow
Explore → Search Results → Vehicle Details → Pickup & Drop-off → Journey Details → Passenger Information → Cross-Border Checklist → Review → Confirmation → My Trips → Trip Details. Back never loses selections: a **booking draft** is held in app state and persisted locally (survives refresh/relaunch for 24 h).

## Per-screen requirements

**1 Explore.** Origin/destination from the active city list (API), route swap, one-way/round-trip, departure date (and return date if round trip), passenger count 1..max, **Search**. Popular routes (CMS) prefill the form. Trust block (CMS). Bottom nav visible. *Rules:* origin ≠ destination; only routes that exist are selectable; date ≥ today + minimum notice **[Confirm]**; return ≥ departure.

**2 Search Results.** Calls search with route, date(s), passengers, luggage. Shows each option with service tag (private/shared), vehicle class + example model, capacity, luggage, departure and *estimated* arrival, duration, fare + fare basis, Select. Filters: All / Private / Shared. States: loading (skeleton), empty (suggest nearby dates, edit search), unavailable/sold out (disabled with reason), error (retry). Round trip: outbound options first, then return options, one combined total. **Behaviour (built in the static app):** recap card of route, date, passengers and trip type with Edit; filter chips All / Private / Shared; each card shows the first departure time (the traveller picks another time on Vehicle Details). A sold-out or too-small option stays in the list, disabled with its reason. Nothing running on the date (or every option unavailable) offers the two days either side that are not in the past, plus Edit search. A failed search is retryable. Round trips choose the outbound ride, then the return ride (step "Ride 1 of 2"), then continue to Vehicle Details with one combined total. The chosen rides are kept in the booking draft and are cleared whenever the route, dates, passengers or bags change.

**3 Vehicle Details.** Image, class/model, capacity, luggage, service type, availability, fare breakdown (from the **quote**), "Confirmed for this service" vs "Illustrative only" blocks (image/model disclaimer is always shown), restrictions. CTA shows the total. **Behaviour (built in the static app):** the photo, a private/shared tag, the vehicle name, model, date and time, an availability banner (or the reason it cannot be booked, with no price), departure-time chips when the option runs several times (the chosen time is kept in the booking draft and the price is quoted again), the facts that are confirmed for this service, the amber "Illustrative only" block, the notes from the policy, and the fare summary from the quote. The pinned bar shows the total and Continue. A quote has a validity time: when it runs out a notice offers Refresh price and Continue stays off until the price is refreshed. A round trip shows the return ride and prices both legs with one service fee.

**4 Pickup & Drop-off.** Choose a designated point or a custom address inside a **service zone**; free-text notes for the driver. Zone rejection shows the error state with designated suggestions. Validation is server-side (zone check) with immediate client hint.

**5 Journey Details.** Time slot (from route slots), passengers, luggage count, special requests (child seat, extra luggage space, quiet ride – list from catalog). Round trip adds return date + slot. Totals update from a re-quote.

**6 Passenger Information.** Lead: full name, phone (country code, default +855, also +84), email (needed for the e-ticket). Other passengers: name only, optional. Privacy note stays visible. No passport data. Keyboards: name=text, phone=phone, email=email. Inline validation messages from design (state `24:835`).

**7 Cross-Border Checklist.** Items come from the CMS (versioned). All required items must be ticked to enable Continue. The acknowledgement is stored with the booking (checklist version + timestamp). Copy never states rules as fact; links to official sources are CMS-managed.

**8 Review.** Itinerary, passengers, pickup/drop-off, fare breakdown, change & cancellation policy (from policy config), and **how you'll pay**. **Phase 1 change from the design:** the primary button reads **"Request booking"** (not "Confirm & pay") and payment methods are *preferences* (bank transfer / KHQR / pay driver) — no card capture. See Gaps.

**9 Confirmation.** Phase 1 default is the **Pending** variant: "Request received — we'll confirm by <SLA>". It shows the booking reference, summary, reminders, View My Trips, Contact support. The **Success** variant ("Booking confirmed") is shown once operations confirms (in My Trips/Trip Details and in the e-ticket email).

**10 My Trips.** Upcoming / Past. Status badge: Confirmed, Pending, Completed, Cancelled. Requires identity (below). Empty state with "Find a ride". **Behaviour (built in the static app):** Upcoming and Past tabs (a trip is upcoming while Requested, Confirmed or In progress; Completed, Cancelled, Declined, Expired and No-show are past). Each card shows the badge, reference, route, date and time, vehicle and party, and the amount (a cancelled trip shows what was refunded). Empty states for no trips at all and for an empty tab. **No verification in the static build:** trips are kept on the device and the list needs no phone code; verification arrives with accounts.

**11 Trip Details.** Reference, status, itinerary, pickup/drop-off instructions, vehicle, passengers, payment summary, border reminders. Actions shown **only when allowed by status and policy**: contact support, request pickup change, cancel (policy applies). **No live tracking in phase 1** (stated in the UI). **Behaviour (built in the static app):** reference with status, route recap, itinerary per leg (pickup, an estimated border time at about 45 % of the way, estimated drop-off, driver notes), vehicle, passengers and contact, the price snapshot taken at booking time with how the traveller intends to pay, border reminders. **Contact support** opens Help. **Change pickup details** sends a request (never instant) and **Cancel booking** shows the fee from the policy before confirming; both appear only for Requested and Confirmed trips. Preview builds with fake data also show a Preview tools card (mark confirmed, completed or declined) that stands in for operations.

**12 Help / Profile.** Help: search, chat/call/Telegram contact (config), cancellation info, FAQ (CMS). Profile: name/phone/email, language, notification preferences, privacy links, **delete my account/data** (required for app stores and local data law). Saved passengers are phase 2 (the Profile design shows them; hide in phase 1). **Behaviour (built in the static app):** Help searches the FAQ (every word must match, in the current language), shows chat and call tiles that open a sheet with the Telegram link or phone number, the support hours and a Copy button (real calling and linking arrive with the launch work), a cancellation banner that opens the terms from the policy settings, and the FAQ as one-open-at-a-time answers. Profile shows the guest from the latest booking (a guest placeholder before the first one), the language (changes live), two notification toggles stored on the device, privacy placeholders, and **Delete my data**, which asks first and then erases trips, the booking draft and preferences from this device (the language stays) and resets everything held in memory. Saved passengers and editing the profile are phase 2.

## Identity and "My Trips" (phase 1)
- **Booking needs no account.** A guest books with name + phone + email. The booking is tied to the phone number.
- **My Trips** is reached by verifying the phone (or email) with a one-time code; a trip can also be opened from the e-ticket email link (reference + verification).
- Full accounts, saved passengers, and social login are phase 2. Decision rationale: lowest friction for a first booking.

## Cross-cutting
- **Languages (decided): English, Khmer (ភាសាខ្មែរ) and Vietnamese (Tiếng Việt) at launch.** Multi-language from day one: all strings externalised (ARB), no concatenated sentences, language picker (first launch = device language if supported, else English; changeable in Profile), content and emails served by language with English fallback, dates/numbers formatted per locale, currency USD. Layouts must survive text expansion (Vietnamese and Khmer run longer) and Khmer line height; every screen is checked in all three languages in Figma before the build task starts (task `App-design-gaps`).
- **Accessibility:** touch targets ≥ 44, text ≥ 12 px, contrast as measured in the design system, never colour alone for status/errors, screen-reader labels, dynamic type respected.
- **PWA:** installable, offline shell + friendly offline message (search/booking need network), update prompt on new version, works on iOS Safari/Android Chrome/desktop. Desktop shows a centred phone-width column.
- **Performance targets (PWA):** first meaningful screen < 4 s on mid-range phone over 4G; bundle budget tracked in CI **[Confirm]**.
- **Analytics events:** `search`, `results_viewed`, `vehicle_selected`, `booking_started`, `step_completed(step)`, `booking_requested`, `booking_error`, `trip_cancel_requested`; UTM/referrer stored on the booking (feeds admin marketing report).
- **Errors:** human sentence + what to do next; API error codes map to translated messages.

## Incoming link to Explore (landing site, campaigns)
`/?from=<city code>&to=<city code>&date=YYYY-MM-DD&pax=<1..max>&utm_*`. Each parameter is checked on its own and ignored when invalid (unknown city, date in the past, passengers above the limit); naming the city already on the other side swaps the two, like the city picker. A link is applied once per open and never overwrites later edits. Only `utm_*` keys with safe values are kept, as attribution.

## Design gaps and deltas (decisions recorded so the build matches the business)
1. **Payment model.** Design shows a card-style "Confirm & pay". Phase 1 = request + manual payment. Change CTA/labels and the Pending panel as default confirmation. *Decision, rationale: goal is real bookings; no gateway yet.*
2. **Pending badge text.** Design says "Pending payment". Use "Pending" with subtext "Awaiting confirmation" (a booking can be pending for confirmation, not only payment). Keep the amber style.
3. **Pickup/drop-off radios** are static in the design; real behaviour is data-driven from catalog + zones.
4. **Search filters, steppers, swap, round-trip fields** are shown as separate state frames; behaviour defined by this document.
5. **Round-trip total** in the design ($193 = 2 × $95 + $3 fee once) is the rule in business rules.
6. **Saved passengers / notification toggles** appear in Profile design but are phase 2.
7. **Contact numbers/hours, Khmer/Vietnamese support, 50% late-cancel fee, service zones, pickup points, slots** in the design are placeholders — real values from [08-business-inputs.md](08-business-inputs.md).
8. **Images** are AI-generated placeholders; replace with licensed/own photos before public launch.
9. **Weekday error in the mock-up:** the design shows "Fri, 14 Nov 2026" but 14 Nov 2026 is a **Saturday** (the calendar grid in the design is correct). Static data uses real weekdays; fix the text in Figma (`App-design-gaps`).
10. **Khmer and Vietnamese layouts:** every screen must be re-checked in both languages (text expansion, Khmer font and line height) and fixed in Figma.
11. **Missing designs:** error/offline/maintenance screens, OTP verification screens, language picker, cancel-booking confirmation sheet, change-pickup request sheet, notification permission prompt, account deletion flow. Add to the Figma file before the related tasks start.

## API dependencies
Catalog + search + quote, create booking, lookup/cancel/change request, OTP, my trips, content, delete account. See [../api/00-api-overview.md](../api/00-api-overview.md).
