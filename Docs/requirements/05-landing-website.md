# Landing website — requirements

Status: draft v1 · 2026-10-29. Public front door: explains who we are, builds trust, ranks in search, sends visitors into the booking PWA, and lets drivers apply. **No Figma design yet**; it should reuse the product tokens/photography. A design task is required first.

## Goals
1. Search visibility for route intent ("Phnom Penh to Ho Chi Minh City by car/bus/private taxi").
2. Convert a visitor into a booking request (deep link into the PWA with the route prefilled).
3. Recruit drivers (application form → admin review).
4. Give support and legal pages a stable home.

## Pages (phase 1)

| Page | Purpose |
|---|---|
| Home | Value proposition, search box that hands off to the PWA, popular routes, how it works, trust (verified drivers, transparent fares, support), vehicles, FAQ teaser, driver CTA |
| Route pages (one per route/direction) | Typical duration, fare "from", pickup points, what to prepare, FAQ, schema.org markup, CTA to book |
| How it works | 3–4 steps: search → request → we confirm → ride |
| Vehicles & services | Private vs shared, capacities, luggage |
| Safety & trust | Verification, support, honest border guidance (official sources only) |
| FAQ | From the same CMS content as the app |
| Contact | Channels + hours (from settings), simple contact form → ops inbox |
| Become a driver | Information + application form |
| About | Short story |
| Legal | Terms, privacy, cancellation policy (same text source as the app) |

Phase 2: blog/guides, partner/agent page, press, reviews, localized domains.

## Behaviour
- **Static-first rendering** with content from the API (CMS) rebuilt/revalidated on publish; pages stay fast and indexable.
- **Languages (decided):** English, Khmer and Vietnamese at launch: `/en`, `/km`, `/vi` routes with `hreflang`, translated metadata and URLs, language switcher, content from the CMS per language. Missing translations fall back to English and are flagged in admin.
- **SEO:** clean URLs, titles/meta per page, sitemap, robots, Open Graph images, structured data (Organization, FAQ, route/Service), Core Web Vitals budget.
- **Booking hand-off:** `https://<app-domain>/?from=pp&to=hcm&date=…&pax=2&utm_*` prefilled; UTM/referrer preserved into the booking.
- **Driver form:** same fields as [04-driver-onboarding-and-portal.md](04-driver-onboarding-and-portal.md); bot challenge; clear consent; success message states what happens next and when. Uploaded files go straight to private storage via the public intake endpoint.
- **Contact form:** rate-limited, creates an ops inbox item and emails the team.
- **Analytics:** page views, CTA clicks, form submits, hand-off to PWA; cookie notice only if required by the analytics tool chosen.
- **Accessibility and performance:** WCAG AA, images optimised, LCP < 2.5 s on 4G.

## Content ownership
Home/route copy and FAQ live in the admin CMS (multilingual). Legal text has an approved version stamp. Images are managed assets with alt text.

## Dependencies
`/v1/public/*` (content, route info, driver application, contact). See [../api/00-api-overview.md](../api/00-api-overview.md).
