# Decision Register

Canonical record of approved decisions. Part 0 is closed. Where a decision was
amended during Part 0 sign-off, the amendment is shown explicitly.

> **Source-of-truth order:** `RTM.md` (requirements/API) → `DDD.md` (database) →
> `AGENTS.md` (process/stack) → `SAD.md` / `TCD.md` (supporting, subordinate).
> [part-0-signoff.md](part-0-signoff.md) records the approvals.

---

## Register

| ID | Topic | Decision | Status |
|---|---|---|---|
| D-01 | Architecture | Modular monolith | Approved |
| D-02 | Backend | Python + FastAPI + Pydantic v2 | Approved |
| D-03 | Frontend | React 19 + **JavaScript** + Vite + Tailwind + React Router | Approved |
| D-04 | Database | PostgreSQL (never in-memory) | Approved |
| D-05 | ORM / migrations | SQLAlchemy 2.x + Alembic | Approved |
| D-06 | Schema source | `DDD.md` (Final Database Specification) | Approved |
| D-07 | Max capacity | 500 seats per event | Approved |
| D-08 | Ticket price | Integer, non-negative, whole currency units | Approved |
| D-09 | Booking outcome | Deterministic success after checks | Approved |
| D-10 | Payment simulation | None | Approved |
| D-11 | Idempotency | Required UUID `Idempotency-Key` | Approved |
| D-12 | Fingerprint | SHA-256 of normalized request | Approved |
| D-13 | Same key/same payload | Replay original result (`200`) | Approved |
| D-14 | Same key/different payload | `409 IDEMPOTENCY_CONFLICT` | Approved |
| D-15 | Failed transaction | Roll back; retry allowed later | Approved |
| D-16 | Inventory locking | Event row `FOR UPDATE` | Approved |
| D-17 | Lock order | Event first, then booking | Approved |
| D-18 | Time authority | PostgreSQL `clock_timestamp()` | Approved |
| D-19 | Venue overlap | `btree_gist` exclusion on `LOWER(BTRIM(venue))` | Approved |
| D-20 | Stale event update | Optimistic `version` check | Approved |
| D-21 | Access token | JWT in frontend memory; `Authorization: Bearer` | Approved |
| D-22 | Refresh token | JWT in HttpOnly cookie; access 15 min, refresh 7 days | Approved |
| D-23 | Logout | Clear refresh cookie; client drops access token; no server session store | Approved |
| D-24 | Session extras | No rotation, no server-side session table, no `token_version`/`is_active` | Approved |
| D-25 | CSRF | Required only for cookie-authenticated state-changing requests (refresh, logout) | Approved |
| D-26 | Role source | Database, never client input or unverified token claims | Approved |
| D-27 | Event reads | Public read (list/search/categories); writes admin-only | Approved |
| D-28 | Development | TDD, one part at a time | Approved |
| D-29 | Deployment | Vercel + Render + Neon; same-origin `/api/*` rewrite | Approved |
| D-30 | Booking columns | `tickets`, `unit_price`, `total_price`; statuses `CONFIRMED`/`CANCELLED` | **Amended in Part 0** |
| D-31 | Total price | FastAPI computes and inserts `total_price`; DB check `total_price = unit_price * tickets`; **not** a generated column | **Amended in Part 0** |
| D-32 | Admin policy | Maximum one ADMIN; one-time seed script | **Amended in Part 0** |
| D-33 | Categories | `Movies`, `Sports`, `Music Concerts`, `Conference` | **Amended in Part 0** |
| D-34 | Admin event cancellation | ADMIN deletes/cancels an event → all its `CONFIRMED` bookings become `CANCELLED`; seats restored | **New in Part 0** |
| D-35 | Error contract | Validation 422, conflicts 409, unsupported media 415; nested `error` envelope | Approved |
| D-36 | Seed data | 1 admin, 10 users, 4 categories, 7–10 events per category; idempotent; env credentials | **New in Part 0** |
| D-37 | Docs location | `docs/` is the specification directory | Approved |
| D-38 | Supporting docs | `DDD.md` is final DB spec; `SAD.md` incomplete/non-authoritative; `Output 4` unavailable | Approved |

---

## Amendment notes

### D-21 / D-22 / D-23 / D-24 / D-25 — auth
The earlier design used HttpOnly cookies for both tokens and session-bound CSRF
on every mutation. The Product Owner selected the approved RTM design instead:

- login returns the access token in the response body; the client keeps it in
  memory and sends `Authorization: Bearer`;
- the refresh token is an HttpOnly cookie scoped to `/api/auth`;
- access TTL 15 minutes, refresh TTL 7 days;
- no refresh rotation, no server-side session table, no `token_version` /
  `is_active`;
- CSRF applies only to the cookie-based `refresh` and `logout` endpoints.

### D-30 / D-31 — booking schema and total price
The RTM/DDD originally specified `ticket_count` and a `BIGINT GENERATED ...
STORED` total. The Product Owner amended this to:

- column name `tickets`;
- FastAPI computes `total_price = unit_price * tickets` and passes it in the
  `INSERT`;
- the database keeps a `CHECK` so a bad writer cannot persist an inconsistent
  total.

### D-32 / D-33 / D-36 — admin and seed
Exactly one ADMIN is seeded once. The seed also creates 10 users, the four
fixed categories, and 7–10 future events per category. The seed is idempotent,
environment-guarded, and reads credentials from environment variables.

### D-34 — admin event cancellation
`DELETE /api/events/{id}` is an ADMIN soft-delete/cancellation. It cancels every
`CONFIRMED` booking for the event, restores their seats, and preserves booking
history. It is blocked once the event has started. A second delete returns 404.

---

## ADR map

| ADR | Decision IDs |
|---|---|
| [001](adr/001-modular-monolith.md) | D-01 |
| [002](adr/002-technology-stack.md) | D-02…D-05 |
| [003](adr/003-database-as-source-of-truth.md) | D-06…D-08, D-19 |
| [004](adr/004-deterministic-booking.md) | D-09, D-10 |
| [005](adr/005-idempotent-booking.md) | D-11…D-15 |
| [006](adr/006-row-locking-and-lock-order.md) | D-16, D-17 |
| [007](adr/007-database-clock-authority.md) | D-18 |
| [008](adr/008-venue-overlap-constraint.md) | D-19 |
| [009](adr/009-optimistic-event-updates.md) | D-20 |
| [010](adr/010-access-and-refresh-tokens.md) | D-21…D-26 |
| [011](adr/011-csrf-and-origin.md) | D-25, D-27, D-29 |
| [012](adr/012-admin-event-cancellation.md) | D-34 |
| [013](adr/013-computed-total-price.md) | D-30, D-31 |

---

## Cross-references

- Part 0 approval: [part-0-signoff.md](part-0-signoff.md)
- Requirements: [RTM.md](RTM.md), [requirements.md](requirements.md)
- Schema: [DDD.md](DDD.md), [database.md](database.md)
