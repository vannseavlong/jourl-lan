# CLAUDE.md

CN12 VIP: cross-border (Cambodia ↔ Vietnam) car booking. Docs index: `Docs/README.md`. Task plan: `Tasks/_plans/Cross-product-master-plan.md`.

## Layout
Root repo (`vannseavlong/jourl-lan`) holds `Docs/`, `Tasks/`, this file, `AGENTS.md`, `CHANGELOG.md`. Sub-repos, each with its own git history and `CLAUDE.md` (only `customer-app/` exists so far):

| Folder | What | Task prefix |
|---|---|---|
| `backend-api/` | NestJS + PostgreSQL API (route groups: public, user, admin, driver) | `API` |
| `customer-app/` | Flutter app + PWA | `App` |
| `admin-web/` | React admin portal (driver portal in phase 2) | `Web` |
| `landing-web/` | Next.js landing site | `Web` |

Commands go in each sub-repo's `CLAUDE.md` once scaffolded.

## Agent rules

Shared rules for every agent live in `AGENTS.md` and apply here too:

@AGENTS.md
