# Product Requirements Document (PRD)

**Product:** Event Ticket Booking System
**Version:** 1.1 — Part 0 approved
**Status:** Approved; implementation not started
**Owner:** Mukesh Kumar Reddy

---

## 1. Summary

A React SPA where customers discover upcoming events, book tickets, review their
bookings, and cancel eligible ones, while a single administrator creates and
manages events, seats, and event cancellation.

Full stack: React + Tailwind SPA, FastAPI REST API, PostgreSQL. Built test-first.

---

## 2. Goals

1. Satisfy every Incubyte assessment requirement.
2. Correct, invariant-safe inventory under concurrency.
3. Safe, retry-friendly, idempotent booking.
4. Secure token authentication and role enforcement.
5. Clean, responsive UX.
6. A codebase and Git history that demonstrate disciplined TDD.

## 3. Non-goals

Real payments, email, WebSockets, microservices, queues, caching layers,
multi-tenancy, OAuth, password reset, MFA, refresh rotation, server-side session
revocation.

---

## 4. Roles

| Role | Summary |
|---|---|
| Guest | Register, log in, browse/search events. |
| USER | Book tickets, view own bookings, cancel own eligible bookings. |
| ADMIN | Create/update/soft-delete events, add seats, cancel an event (which cancels its bookings). Cannot book or use My Bookings. |

Exactly **one** ADMIN exists, created by the seed script. Roles come from the
database, never from client input.

---

## 5. Functional scope

### 5.1 Authentication
- Register with `name`, `email`, `password`; always `USER`.
- Login returns an access JWT in the body and sets an HttpOnly refresh cookie.
- Access token in frontend memory, sent as `Authorization: Bearer`; 15 min.
- Refresh cookie: 7 days; `POST /api/auth/refresh` returns a new access token.
- Logout clears the refresh cookie.
- CSRF only for refresh/logout.
- Argon2id password hashing.

### 5.2 Event management
- ADMIN creates, updates, soft-deletes events and adds seats.
- Public list/search by name, venue, category, date range, price range.
- Categories: `Movies`, `Sports`, `Music Concerts`, `Conference`.
- Soft-delete cancels the event’s confirmed bookings and restores their seats.
- Updates/deletes/add-seats blocked after start.

### 5.3 Booking
- USER books an integer quantity `tickets` ≥ 1 with a required
  `Idempotency-Key` UUID.
- Inventory decreases atomically; `unit_price` is snapshotted; FastAPI computes
  and inserts `total_price`.
- Booking stores user, event, tickets, unit_price, total_price, booked_at,
  status.

### 5.4 Cancellation
- Owner-only; non-owner → 404.
- Before event start.
- Exactly once; seats restored exactly once.
- ADMIN event cancellation cascades to all confirmed bookings.

---

## 6. Business rules

| ID | Rule |
|---|---|
| REQ-BR-01 | Event code unique on create **and** update. |
| REQ-BR-02 | `tickets` is a whole number ≥ 1. |
| REQ-BR-03 | `tickets` ≤ `available_seats`; otherwise reject and change nothing. |
| REQ-BR-04 | Already-started events cannot be booked. |
| REQ-BR-05 | Persist user, event, tickets, unit_price, total_price, time, status. |
| REQ-BR-06 | Only the owner can cancel a booking; non-owner → 404. |
| REQ-BR-07 | Cancellation only before event start. |
| REQ-BR-08 | Cancellation restores seats. |
| REQ-BR-09 | A booking cannot be cancelled twice. |
| REQ-BR-10 | Event creation requires a future start; updates/delete/add-seats fail after start. |
| REQ-BR-11 | Admin event cancellation cancels confirmed bookings and restores seats. |
| REQ-BR-12 | Maximum one ADMIN. |

Invariants: `0 ≤ available_seats ≤ total_seats ≤ 500`; integer non-negative
price; normalized venue/time exclusion; idempotency unique per user.

---

## 7. Key journeys

1. Register → log in → browse → book → confirmation → My Bookings.
2. Search/filter → book a quantity.
3. Cancel an eligible booking → seats restored.
4. Admin logs in → creates event → adds seats → updates → cancels event, which
   cancels its bookings.
5. Retry a booking after timeout → same result, no double deduction.
6. Two users race for the last seat → one succeeds, one gets a clear 409.

---

## 8. Non-functional requirements

| Area | Requirement |
|---|---|
| Correctness | DB-enforced invariants; deterministic booking. |
| Concurrency | No oversell, double restore, lost admin update, or venue clash. |
| Security | Bearer access tokens, HttpOnly refresh, CSRF on cookie endpoints, Argon2id, no leakage. |
| Performance | Responsive at assignment scale (≤500 seats/event). |
| UX | Responsive, accessible, clear loading/error/empty states. |
| Quality | TDD, lint-clean, consistent error envelope. |
| Portability | Local setup from README with env vars only. |

---

## 9. Seed data

One-time, idempotent, environment-guarded script:

- 1 ADMIN;
- 10 USERs;
- 4 categories (`Movies`, `Sports`, `Music Concerts`, `Conference`);
- 7–10 future events per category (28–40 events), unique codes, valid
  capacities, non-overlapping venue/time slots.

Credentials come from `SEED_ADMIN_EMAIL`, `SEED_ADMIN_PASSWORD`,
`SEED_USER_PASSWORD`.

---

## 10. Definitions of done

- Behaviour covered by a test that failed first, then passed.
- Unit + integration + API tests as appropriate; concurrency proven on real
  PostgreSQL.
- Error paths use the agreed envelope.
- No invariant can be violated through the API.
- Lint clean; docs updated; AI co-author trailer on AI-assisted commits.

---

## 11. Assumptions

- Events have `start_at` and `end_at`; the assessment’s single “date and time”
  maps to `start_at`.
- Prices are whole currency units (integers).
- Event reads are public; writes are admin-only.
- The single admin is seeded out-of-band.
- Client-side availability is advisory; the server is authoritative.

---

## 12. Release plan

Parts 0–10 (see [roadmap.md](roadmap.md)). Part 0 is approved.
