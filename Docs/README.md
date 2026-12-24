# Docs index

| Folder | What is in it | Read when |
|---|---|---|
| [requirements/](requirements/) | What we build and why | You need business rules or screens |
| [architecture/](architecture/) | How the system works | You touch data, jobs or events |
| [api/](api/) | The contract between client and backend (current) | You call or build an endpoint |
| [archive/](archive/) | Superseded; do not follow | History only |

## Start here (KOCHAR · គោចរ, planning v1)
1. [requirements/00-product-overview.md](requirements/00-product-overview.md): what, for whom, principles, glossary
2. [requirements/07-roadmap-phases.md](requirements/07-roadmap-phases.md): phase 1 scope and exit tests
3. [architecture/00-system-overview.md](architecture/00-system-overview.md) and [architecture/01-tech-stack.md](architecture/01-tech-stack.md): how it fits and why
4. [requirements/08-business-inputs.md](requirements/08-business-inputs.md): what the business must decide
5. Task plan: [../Tasks/_plans/Cross-product-master-plan.md](../Tasks/_plans/Cross-product-master-plan.md)

| Surface | Requirements | Architecture |
|---|---|---|
| Customer app + PWA | [01-customer-app-pwa](requirements/01-customer-app-pwa.md) | [06-customer-app-architecture](architecture/06-customer-app-architecture.md), [04-frontend](architecture/04-frontend.md) (tokens) |
| Admin portal | [03-admin-portal](requirements/03-admin-portal.md) | [04-frontend](architecture/04-frontend.md) |
| Drivers (manual now, portal later) | [04-driver-onboarding-and-portal](requirements/04-driver-onboarding-and-portal.md) | [02-backend](architecture/02-backend.md) |
| Landing website | [05-landing-website](requirements/05-landing-website.md) | [04-frontend](architecture/04-frontend.md) |
| Backend and API | [02-business-rules](requirements/02-business-rules.md), [06-operations-phase1](requirements/06-operations-phase1.md) | [02-backend](architecture/02-backend.md), [03-data-model](architecture/03-data-model.md), [05-infra-security](architecture/05-infra-security.md), [../api/00-api-overview](api/00-api-overview.md) |

**Brand (KOCHAR · គោចរ):** logo files and usage rules in [brand/](brand/README.md).

**Where to put new docs:** product and business facts → `requirements/`; how it works → `architecture/`; endpoints → `api/`; a finished or replaced doc → `archive/` with a banner pointing to its replacement. Sync rules: root `AGENTS.md` ("Docs").
