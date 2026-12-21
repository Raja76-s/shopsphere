# ShopSphere – Project State

_Last updated: 2026-12-21 (Day 1)_

## Current status
Day 1 of 30. Repository skeleton created (SHOP-1, in review). No application code yet.

## Implemented features
- Repository skeleton, README, `.gitignore`, `.gitattributes`
- ADR-0001: Modular monolith

## Pending features
Auth (JWT), RBAC, catalog, cart/wishlist, inventory, orders, payment sandbox, refunds,
seller onboarding, shipping, notifications, admin/analytics, audit logs, support workflows.

## Technology stack
| Area | Choice | Status |
|---|---|---|
| Backend | Java 21 (Temurin), Spring Boot, Maven | Planned (Day 8) |
| Frontend | Next.js, TypeScript, Tailwind | Planned (Day 6–7) |
| Database | PostgreSQL | Planned (Day 5) |
| Cache / Messaging | Redis, Kafka | Planned (Day 18–19) |
| DevOps | Docker, GitHub Actions, AWS | Planned (Day 21–23) |

## Architecture
Modular monolith, single PostgreSQL DB, module-owned tables. See `docs/adr/ADR-0001-modular-monolith.md`.

## Folder structure
```
shopsphere/
├── backend/            # Spring Boot app (Day 8)
├── frontend/           # Next.js app (Day 7)
├── docs/
│   ├── PROJECT_STATE.md
│   ├── adr/
│   ├── requirements/
│   ├── design/
│   └── runbooks/
├── .gitignore
├── .gitattributes
└── README.md
```

## Database schema
TBD (Day 5).

## API endpoints
TBD (Day 9).

## Environment setup
- Git 2.56, Temurin JDK 21, IntelliJ IDEA 2025.3, VS Code, Node.js 26
- ⚠️ Oracle JDK 22 is earlier on PATH; must switch to JDK 21 before Day 8 (Maven uses JAVA_HOME).
- ⚠️ `%USERPROFILE%\.local\bin` (Claude Code CLI) may need to be added to PATH.

## Git branch and commit status
- Branches: `main`, `develop`, `feature/SHOP-1-project-skeleton`
- Remote: `origin` → https://github.com/Raja76-s/shopsphere (all 3 branches pushed)
- Open PR: #1 SHOP-1 (feature → develop), in review

## Testing status
No code yet, no tests.

## Deployment status
Not deployed. No environments yet.

## Known bugs
None.

## Technical debt
None.

## Security concerns
- Secrets must never be committed (`.env` ignored; use `.env.example` for templates).

## Performance concerns
None yet.

## Current incidents
None.

## Next day plan (Day 2)
Java fundamentals (variables, methods, control flow, JVM basics) + first BRD/PRD draft for ShopSphere.
