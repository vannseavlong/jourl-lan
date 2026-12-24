# App-pwa-static-preview — PWA packaging and team preview

- **ID:** T-0009
- **Owner:** owner (agent: Claude)
- **Claimed by:** none
- **Started / updated:** – / 2026-10-29
- **Due:** none
- **Depends on:** `App-help-profile`
- **Tier:** T3 · release/security files (headers, service worker, hosting)
- **Size / round:** M / R9 of `Tasks/_plans/App-static-prototype.md`
- **Touches:** customer-app: `web/`, build scripts, hosting config

## Goal
Make the web build installable, secure and viewable by the team on a preview URL.

## Docs and design
- Plan: `Tasks/_plans/App-static-prototype.md` · Architecture: `Docs/architecture/06-customer-app-architecture.md` · Requirements: `Docs/requirements/01-customer-app-pwa.md`, `02-business-rules.md` · Tokens: `Docs/architecture/04-frontend.md`
- Figma: https://www.figma.com/design/ctYWBeqyb6VGn0Apr5L0sO (node ids in the doc above and in the checklist)

## Done when
- [ ] Web manifest, icons (placeholder), theme colour, service worker with versioned update prompt, offline shell + friendly offline message
- [ ] `web/_headers` finalised: CSP (documented exceptions for Flutter web), `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`, caching rules; checked against the build
- [ ] Release build flags (WASM/CanvasKit choice recorded), bundle size and first-load measured and recorded against a budget
- [ ] Preview hosting set up on the owner-chosen provider with access protection; rollback = redeploy previous build; instructions in README
- [ ] APP_ENV=preview build shows the preview-tools menu; production build does not
- [ ] Release plan (G10) written in the task file
- [ ] Definition of Done in doc 06 met (analyzer clean, tests green, runs on Chrome and matches Figma, en/km/vi checked, accessibility, docs updated)

## Gates (T3)
- G1 · G2 · G3 (new + edge cases) · G4 · G5 strict review · G6 security review · G7 · G8 · G9 owner review (review pack + demo) · G10 release plan (rollback, who monitors) · G11 changelog

## Notes
Static build: fake data only, no network. Keep View/ViewModel free of data-layer imports so the API can replace the fakes later.
