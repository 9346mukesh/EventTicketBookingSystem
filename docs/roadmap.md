# Implementation Roadmap

Eleven parts (0–10). Part 0 is approved. TDD is mandatory.

---

## TDD cycle [REQUIRED]

**RED** — one failing test for one behaviour; confirm it fails for the right
reason.
**GREEN** — smallest production change to pass.
**REFACTOR** — improve design; re-run tests.

---

## Test layers

| Layer | Tool | Covers |
|---|---|---|
| Unit | pytest | Pure rules: quantity, eligibility, price, fingerprint, UUID validation, cancellation eligibility. |
| Integration | pytest + **real PostgreSQL** | Constraints, triggers, transactions, row locks, concurrent booking/cancel, exclusion, rollback. |
| API | HTTPX | Status codes, validation, auth/authz, response shape, cookies, error envelope. |
| Frontend | Vitest + RTL | User-visible behaviour. |
| E2E | Playwright | Customer and admin journeys. |

SQLite/in-memory never substitutes for PostgreSQL concurrency tests.

---

## Parts

### Part 0 — Project specification and planning ✅
Requirements, architecture, schema, API contract, ADRs, correction register,
task breakdown. **Approved 2026-12-12.**

### Part 1 — Repository and development environment ✅

Fresh Git repo; `backend/` + `frontend/`; `uv` + pinned `requirements.txt` +
FastAPI + Ruff + `pytest.ini`; Vite + React 19 + JavaScript + Tailwind + Vitest;
`.env` configuration; README foundation; CI skeleton with PostgreSQL 16.
**Exit:** both apps start; lint and initial test commands run.

**Closed 2026-12-12:** backend 25 tests and frontend 3 tests pass, both linters
are clean, the production frontend build succeeds, and `/api/health` plus the SPA
shell were smoke-tested. CI is green, including the PostgreSQL 16 service and
connectivity check.

### Part 2 — Database foundation
PostgreSQL; SQLAlchemy models; Alembic; `pgcrypto` + `btree_gist`; `users`,
`events`, `bookings`; checks, exclusion, trigger; first migration; seed script
(1 admin, 10 users, 4 categories, 7–10 events each); integration tests.
**Exit:** migrations apply cleanly; schema/trigger/seed tests pass.

### Part 3 — Authentication and authorization
Register, login, Argon2id, access JWT (memory/Bearer), refresh HttpOnly cookie,
CSRF for refresh/logout, logout, `me`, single-admin guard, roles.
**Exit:** auth/security tests pass.

### Part 4 — Event management
Create/list/search/detail/update/soft-delete/add-seats; categories; future-only
creation; lifecycle trigger; venue overlap; optimistic version.
**Exit:** event API + DB constraint tests pass.

### Part 5 — Booking and idempotency
Validation, `Idempotency-Key`, SHA-256 fingerprint, replay/conflict, event-row
lock, `unit_price` snapshot, FastAPI-computed `total_price`, atomic decrement,
last-seat concurrency.
**Exit:** booking + concurrency tests pass.

### Part 6 — Booking history and cancellation
`/bookings/me`, owner-only cancel, non-owner 404, deadline, double-cancel,
atomic restore, admin event-cancellation cascade, concurrent cancellation.
**Exit:** cancellation + inventory tests pass.

### Part 7 — React frontend
Auth screens (memory access token + refresh), event discovery/search, booking,
My Bookings, cancellation, admin event management + add seats, loading/error
states, responsive UI.
**Exit:** component and user-flow tests pass.

### Part 8 — Integration and quality assurance
API integration, Playwright journeys, security tests, concurrency tests,
regression, reconciliation check, coverage/lint report.
**Exit:** all journeys work; regression suite green.

### Part 9 — CI/CD and deployment
GitHub Actions; ephemeral PostgreSQL; Vercel (frontend), Render (backend), Neon
(Postgres); same-origin `/api/*` rewrite; production cookie/CORS/CSRF config;
smoke tests.
**Exit:** CI green; deployed smoke tests pass.

### Part 10 — Submission preparation
README, screenshots, test report, My AI Usage, `prompts/`, Git history audit,
public repo or verified bundle.
**Exit:** all deliverables ready.

---

## Suggested commit narrative [REQUIRED]

```
test: add failing test for last-seat race condition
feat: lock event row during booking to prevent oversell
refactor: extract booking transaction into service
```

Every AI-assisted commit ends with two blank lines then:

```
Co-authored-by: OpenCode <opencode@users.noreply.github.com>
```

---

## Critical path

`Part 1 → Part 2 → Part 3 → Part 4 → Part 5 → Part 6 → Part 7 → Part 8 →
Part 9 → Part 10`

Parts 5 and 6 must not start before the DB constraints and auth guard exist.

---

## Cross-references

- [prd.md](prd.md)
- [development-tasks.md](development-tasks.md)
- [part-0-signoff.md](part-0-signoff.md)
