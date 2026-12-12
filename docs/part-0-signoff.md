# Part 0 — Sign-off (Approved)

**Status:** Approved — Part 0 closed.
**Approved by:** Product Owner.
**Date:** 2026-12-12.

This records the final resolutions that superseded the earlier drafts. All
conflicting documents have been aligned to these decisions.

---

## 1. Corrections accepted

| # | Correction | Resolution |
|---|---|---|
| C-1 | PDF marks event reads “(Protected)”, but the SPA browses before login. | Public read; protected write. |
| C-2 | PDF says one “date and time”; schema has `start_at` + `end_at`. | Assignment time = `start_at`; `end_at` for overlap. |
| C-3 | Idempotency is not in the PDF. | Additive requirement; `{ "tickets": n }` preserved. |
| C-4 | PDF defines cancellation only by “before start”. | Add ownership, no-double-cancel, DB clock. |
| C-5 | Admin creation unspecified. | One-time seed script; maximum one ADMIN. |
| C-6 | Duplicate code required on update too. | Both create and update tested. |
| C-7 | `ticket_count` / generated total in earlier docs. | `tickets`; FastAPI computes `total_price`. |
| C-8 | Admin event cancellation undefined. | Cascade-cancel confirmed bookings; restore seats. |
| C-9 | SAD said TypeScript; AGENTS said JavaScript. | React + JavaScript. |

---

## 2. Final resolutions

### Authentication
- Access JWT in frontend memory; `Authorization: Bearer`; 15 min.
- Refresh JWT in HttpOnly cookie; 7 days.
- Login returns the access token; refresh returns a new access token.
- Logout clears the refresh cookie; client drops the access token.
- No rotation, no server-side session table, no `token_version` / `is_active`.
- CSRF only for refresh/logout.
- Argon2id password hashing; min 8 chars; login throttle 5/15 min.

### Database
- `users`: `id, name, email, password_hash, role, created_at, updated_at`;
  lower(email) unique; max one ADMIN.
- `events`: `available_seats` (not `seats_available`), `total_seats` 1–500,
  category check, normalized venue/time exclusion, `version >= 1`, trigger.
- `bookings`: `tickets`, `unit_price`, `total_price BIGINT`,
  `status` `CONFIRMED`/`CANCELLED`, `request_hash varchar(64)`,
  unique `(user_id, idempotency_key)`, `CHECK (total_price = unit_price * tickets)`.
- `total_price` is computed by FastAPI and inserted; **not** generated.
- FKs `ON DELETE RESTRICT`; booking history preserved.

### Booking and cancellation
- Event-row `FOR UPDATE`; event-first lock order; DB `clock_timestamp()`.
- Idempotency on `bookings`; replay 200; conflict 409; no TTL.
- Owner-only cancellation; non-owner 404; after start / already cancelled 409.
- Admin event delete: soft-delete + cancel confirmed bookings + restore seats;
  second delete 404; 204 response.

### Events and categories
- Future-only creation; any update/delete/add-seats after start → 409.
- Public read; admin write.
- Categories: `Movies`, `Sports`, `Music Concerts`, `Conference`.
- `PUT` full representation with required `version`.
- `DELETE` is soft delete with booking cascade.

### Seed
- One-time, idempotent, environment-guarded.
- 1 admin, 10 users, 4 categories, 7–10 future events per category.
- Credentials from `SEED_ADMIN_EMAIL`, `SEED_ADMIN_PASSWORD`,
  `SEED_USER_PASSWORD`.

### Errors and deployment
- Validation 422; business conflicts 409; unsupported media 415; nested
  `{ "error": { "code", "message", "details" } }`.
- Vercel + Render + Neon; same-origin `/api/*` rewrite; CORS only for local dev.
- Docs live in `docs/`; `DDD.md` is the Final Database Specification;
  `SAD.md` is incomplete/non-authoritative; “Output 4” unavailable.

---

## 3. Sign-off checklist

- [x] C-1…C-9 accepted.
- [x] Auth design (RTM) accepted.
- [x] Final schema accepted.
- [x] Single-admin + seed data accepted.
- [x] Admin event cancellation accepted.
- [x] Error contract accepted.
- [x] Deployment topology accepted.
- [x] `PRD`, `RTM`, `DDD`, `API contract`, task breakdown accepted.
- [x] All earlier open items resolved.

Part 0 is closed. Part 1 may begin.
