# Documentation Index — Event Ticket Booking System

**Status:** Part 0 approved (2026-12-12); Part 1 complete (2026-12-12, CI green).
Implementation of Part 2 has not started.
**Sources:** Incubyte TDD Kata PDF + approved project design.

This folder is the durable specification. Read it before planning or coding.

---

## Source-of-truth order

1. **`RTM.md`** — approved requirements, API/DB contract.
2. **`DDD.md`** — Final Database Specification.
3. **`AGENTS.md`** — process, stack, Git/AI rules.
4. **Supporting docs** — `SAD.md` (incomplete/non-authoritative), `TCD.md`
   (draft), the implementation-facing summaries below.

If two files disagree, follow this order and raise the conflict before coding.

---

## Document map

| Document | Answers |
|---|---|
| [RTM.md](RTM.md) | Approved requirements, acceptance criteria, test-case IDs, status. |
| [DDD.md](DDD.md) | Authoritative schema, ERD, constraints, triggers, indexes. |
| [SAD.md](SAD.md) | Architecture baseline (incomplete; non-authoritative until finished). |
| [TCD.md](TCD.md) | Draft API test cases (131 planned). |
| [prd.md](prd.md) | Product scope, roles, journeys, seed, definitions of done. |
| [requirements.md](requirements.md) | Assignment facts, requirement IDs, business rules. |
| [architecture.md](architecture.md) | Stack, modules, deployment topology, non-goals. |
| [database.md](database.md) | Implementation-facing schema summary + reference DDL. |
| [api-contract.md](api-contract.md) | Endpoints, payloads, error envelope, status codes. |
| [booking-and-concurrency.md](booking-and-concurrency.md) | Booking flow, idempotency, lock order, race playbook. |
| [auth-security.md](auth-security.md) | Access/refresh tokens, cookies, CSRF, authz matrix. |
| [decisions.md](decisions.md) | Decision register D-01…D-38. |
| [part-0-signoff.md](part-0-signoff.md) | Part 0 approval record. |
| [open-items.md](open-items.md) | Resolution log (no open items). |
| [roadmap.md](roadmap.md) | Parts 0–10 and exit conditions. |
| [development-tasks.md](development-tasks.md) | Granular TDD task breakdown. |
| [ai-and-git.md](ai-and-git.md) | AI co-author policy, `prompts/`, submission. |
| [adr/](adr/README.md) | Architecture Decision Records. |

---

## Key approved facts

- Backend: Python + FastAPI + Pydantic v2 + SQLAlchemy 2.x + Alembic.
- Backend dependencies: fully pinned in `backend/requirements.txt`.
- Frontend: React 19 + **JavaScript** + Vite + Tailwind + React Router.
- Database: PostgreSQL (Neon in deployment), `pgcrypto` + `btree_gist`; CI uses PostgreSQL 16.
- Auth: access JWT in memory + `Authorization: Bearer` (15 min); refresh JWT in
  HttpOnly cookie (7 days); CSRF only for refresh/logout.
- Admin: exactly one, created by an idempotent seed script.
- Categories: `Movies`, `Sports`, `Music Concerts`, `Conference`.
- Booking: `tickets`, `unit_price`, `total_price` (computed by FastAPI);
  statuses `CONFIRMED`/`CANCELLED`; required UUID `Idempotency-Key`.
- Concurrency: event-row `FOR UPDATE`, event-first lock order, DB
  `clock_timestamp()`, optimistic `version`, GIST venue exclusion.
- Admin event delete: soft-delete + cancel confirmed bookings + restore seats.
- Deployment: Vercel + Render + Neon; same-origin `/api/*` rewrite.

---

## Labels

- **[REQUIRED]** — explicitly in the Incubyte assignment.
- **[DECIDED]** — approved project decision.
- **[IMPL]** — proposed technical method, not proof of implementation.
- **[OPEN]** — unresolved; do not implement around it.

---

## Maintenance

- Change a decision in [decisions.md](decisions.md) and every affected doc in the
  same commit.
- Keep requirement/test IDs stable.
- Do not report implementation status without evidence.
