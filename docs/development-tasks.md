# Development Task Breakdown

Granular, ordered tasks for Parts 0–10. Every implementation task is test-first.

**Conventions**
- IDs: `T<part>.<n>`.
- “Depends” lists task IDs.
- “Proof” is the test/command that demonstrates completion.
- Done = proof passes + docs updated + AI trailer on AI-assisted commits.

---

## Part 0 — Specification and planning ✅

| ID | Task | Proof |
|---|---|---|
| T0.1 | Consolidate requirements and traceability | `RTM.md` |
| T0.2 | Finalize architecture and deployment | `architecture.md` |
| T0.3 | Finalize schema and invariants | `DDD.md`, `database.md` |
| T0.4 | Finalize API contract and errors | `api-contract.md` |
| T0.5 | Record decisions and ADRs | `decisions.md`, `adr/` |
| T0.6 | Resolve open items | `part-0-signoff.md` |
| T0.7 | Approve task breakdown | this file |

**Closed 2026-12-12.**

---

## Part 1 — Repository and development environment

| ID | Task | Depends | Proof |
|---|---|---|---|
| T1.1 | Fresh Git repo, `.gitignore`, `.editorconfig` | T0.7 | first commit after assessment date |
| T1.2 | Backend: `uv` venv, `requirements.txt`, FastAPI, Pydantic v2, Ruff, `pytest.ini` | T1.1 | `.venv/bin/pytest` runs |
| T1.3 | Frontend: Vite + React 19 (JavaScript) + Tailwind + ESLint + Vitest | T1.1 | `npm run dev`, `npm test` |
| T1.4 | `.env.example` for backend/frontend | T1.2, T1.3 | documented keys, no secrets |
| T1.5 | Makefile/scripts for lint/test/dev | T1.2, T1.3 | `make test` |
| T1.6 | README foundation | T1.2–T1.5 | follow README → apps start |
| T1.7 | CI skeleton (lint + unit tests + PostgreSQL 16 service) | T1.2, T1.3 | workflow green on push |

**Closed 2026-12-12.** Backend and frontend lint/test commands pass, both apps
start, and the production frontend build succeeds. Backend dependencies are
fully pinned and PostgreSQL 16 is wired into CI. Both CI jobs are green: backend
(with the PostgreSQL service and connectivity check) and frontend.

---

## Part 2 — Database foundation

| ID | Task | Depends | Proof |
|---|---|---|---|
| T2.1 | Test DB fixture against real PostgreSQL | T1.2 | integration test connects |
| T2.2 | Enable `pgcrypto`, `btree_gist` | T2.1 | migration applies |
| T2.3 | `users` model: name, email, role, timestamps; lower(email) unique; single-admin partial unique | T2.1 | constraint tests |
| T2.4 | `events` model: category check, capacity/price checks, `available_seats`, `version`, exclusion, trigger | T2.3 | constraint/trigger tests |
| T2.5 | `bookings` model: `tickets`, `unit_price`, `total_price` check, uppercase status, idempotency unique | T2.4 | constraint tests |
| T2.6 | Alembic baseline + reversible migrations | T2.2–T2.5 | upgrade/downgrade clean |
| T2.7 | Listing/search indexes | T2.4 | `EXPLAIN` sanity |
| T2.8 | Seed script: 1 admin, 10 users, 4 categories, 7–10 events each; idempotent; env credentials | T2.6 | rerun-safe seed test |
| T2.9 | Schema/trigger/seed integration suite | T2.6–T2.8 | green on PostgreSQL |

---

## Part 3 — Authentication and authorization

| ID | Task | Depends | Proof |
|---|---|---|---|
| T3.1 | Argon2id hashing + policy + verification | T1.2 | unit tests |
| T3.2 | Registration `{name,email,password}` → 201 `{user}`, USER only | T2.3, T3.1 | API tests; duplicate 409 |
| T3.3 | Login → access token body + refresh HttpOnly cookie | T3.1, T3.2 | cookie/response tests |
| T3.4 | Bearer auth dependency; load DB user/role | T3.3 | protected route 401/200 |
| T3.5 | Refresh endpoint (cookie → new access token) | T3.4 | refresh tests |
| T3.6 | CSRF token endpoint + verify refresh/logout | T3.5 | CSRF pass/fail |
| T3.7 | Logout clears refresh cookie | T3.5 | post-logout test |
| T3.8 | Role guard USER/ADMIN; single-admin enforcement | T3.4 | 403 tests; second admin rejected |
| T3.9 | `GET /api/auth/me` | T3.4 | shape test |
| T3.10 | Login throttling (5/15 min) | T3.3 | 429 test |

---

## Part 4 — Event management

| ID | Task | Depends | Proof |
|---|---|---|---|
| T4.1 | Create event (admin): future start, category enum, no client `available_seats`, `total_seats` 1–500 | T2.4, T3.8 | 201 + validation tests |
| T4.2 | Public list upcoming events (non-deleted) | T2.4, T4.1 | excludes past/deleted |
| T4.3 | Search/filter (name, venue, category, dates, price, pagination) | T4.2 | parameterised tests |
| T4.4 | Event detail endpoint | T4.2 | 200/404 |
| T4.5 | Categories endpoint | T4.1 | four values |
| T4.6 | Update event: full representation + `version`; block after start | T4.1 | stale 409, started 409 |
| T4.7 | Add seats: positive, cap 500, lock, block after start | T4.1 | concurrency/cap tests |
| T4.8 | Soft-delete: cancel confirmed bookings, restore seats, block after start, second delete 404 | T4.6, T2.5 | cascade + restore tests |
| T4.9 | Venue-overlap rejection (normalized) | T2.4 | 409 on overlap |
| T4.10 | Event error paths | T4.1–T4.9 | envelope tests |

---

## Part 5 — Booking and idempotency

| ID | Task | Depends | Proof |
|---|---|---|---|
| T5.1 | `tickets` validation (integer ≥ 1) | T2.5 | unit + API tests |
| T5.2 | `Idempotency-Key` UUID validation | T5.1 | 422 tests |
| T5.3 | SHA-256 fingerprint | T5.1 | stable-hash tests |
| T5.4 | Event-row `FOR UPDATE` + availability check | T2.4, T5.1 | last-seat race |
| T5.5 | DB-clock eligibility + soft-delete check | T5.4 | boundary tests |
| T5.6 | Snapshot `unit_price`; FastAPI computes `total_price` | T5.4 | math/snapshot tests |
| T5.7 | Atomic insert + decrement | T5.4–T5.6 | rollback test |
| T5.8 | Replay same key/same payload → 200 | T5.7 | no second booking |
| T5.9 | Same key/different payload → 409 | T5.8 | conflict test |
| T5.10 | Concurrent duplicate key → one booking | T5.8 | concurrency test |
| T5.11 | Booking response contract | T5.7 | schema test |

---

## Part 6 — Booking history and cancellation

| ID | Task | Depends | Proof |
|---|---|---|---|
| T6.1 | `GET /api/bookings/me` with event details + `can_cancel` | T5.11 | shape/filter tests |
| T6.2 | Owner check; non-owner → 404 | T5.7, T3.8 | 404 test |
| T6.3 | Event-started rejection (DB clock) | T5.5 | 409 test |
| T6.4 | Event-first, booking-second lock; state re-read | T5.4 | lock-order test |
| T6.5 | Cancel → CANCELLED + restore once | T6.4 | double-cancel 409 |
| T6.6 | Cancel vs book concurrency | T6.4 | inventory preserved |
| T6.7 | Admin event-cancel cascade (covered in T4.8) | T4.8 | cascade test |

---

## Part 7 — React frontend

| ID | Task | Depends | Proof |
|---|---|---|---|
| T7.1 | API client: Bearer, refresh-on-401, CSRF for refresh/logout, error mapping | T3.3–T3.7 | unit tests |
| T7.2 | Auth context + route guards (memory access token) | T7.1 | RTL tests |
| T7.3 | Register + login pages | T7.2 | RTL tests |
| T7.4 | Event list + loading/empty/error | T7.1, T4.2 | RTL tests |
| T7.5 | Search/filter UI | T7.4, T4.3 | RTL tests |
| T7.6 | Event detail + Book (disabled sold-out/started) | T7.4, T5.11 | RTL tests |
| T7.7 | My Bookings + Cancel | T7.2, T6.1 | RTL tests |
| T7.8 | Admin event CRUD + add seats + cancellation warning | T7.2, T4.1–T4.8 | RTL tests |
| T7.9 | Responsive/accessibility pass | T7.1–T7.8 | checklist |

---

## Part 8 — Integration and quality assurance

| ID | Task | Depends | Proof |
|---|---|---|---|
| T8.1 | Playwright customer journey | T7.3–T7.7 | E2E green |
| T8.2 | Playwright admin journey (incl. event cancel cascade) | T7.8 | E2E green |
| T8.3 | Security tests (authz, CSRF, cookies, token handling) | T3.x | green |
| T8.4 | Concurrency/regression suite | T5.x, T6.x | green |
| T8.5 | API contract conformance | T4–T6 | checklist |
| T8.6 | Inventory reconciliation check | T5.x | zero drift |
| T8.7 | Coverage/lint/performance sanity | all | report |

---

## Part 9 — CI/CD and deployment

| ID | Task | Depends | Proof |
|---|---|---|---|
| T9.1 | GitHub Actions: lint + backend/frontend tests | T1.7 | green on PR |
| T9.2 | Ephemeral PostgreSQL service in CI | T8.4 | integration tests in CI |
| T9.3 | Neon database + secrets | T2.6 | `alembic upgrade` on Neon |
| T9.4 | Render backend deploy + health check | T3–T6 | health 200 |
| T9.5 | Vercel frontend + `/api/*` rewrite | T7, T9.4 | live booking works |
| T9.6 | Production cookie/CSRF/CORS config | T3.6 | live auth works |
| T9.7 | Smoke test + rollback notes | T9.5 | documented |

---

## Part 10 — Submission preparation

| ID | Task | Depends | Proof |
|---|---|---|---|
| T10.1 | Final README (overview, setup, screenshots) | T9.5 | follows cleanly |
| T10.2 | “My AI Usage” section | — | complete |
| T10.3 | `prompts/` full exports + index | — | audit passes |
| T10.4 | Test report | T8.7 | results attached |
| T10.5 | Git history review (TDD, trailers, no secrets) | — | audit passes |
| T10.6 | Public repo or verified bundle | T10.5 | ready |
| T10.7 | Final repository audit | all | checklist complete |

---

## Critical path

`T1.1 → T1.2/T1.3 → T2.1 → T2.4/T2.5 → T2.6 → T3.x → T4.x → T5.x → T6.x →
T7.x → T8.x → T9.x → T10.x`

Parts 5 and 6 must not start before DB constraints and the auth guard exist.
