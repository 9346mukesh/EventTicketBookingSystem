# Requirements Traceability Matrix (RTM)

## Event Ticket Booking System — Incubyte TDD Kata

**Version:** 1.0 — Final Review Draft
**Document owner:** Product Owner
**Status:** Submitted for Product Owner approval

---

## 1. Purpose

This document maps the requirements from the Incubyte assessment and the approved project design to their implementation components, acceptance criteria, TDD test cases and current status.

It provides traceability from requirement to implementation and verification. It also distinguishes formal assessment requirements from additional engineering improvements.

## 2. Approved technical baseline

The following decisions are authoritative for this RTM:

| Area                    | Approved decision                                 |
| ----------------------- | ------------------------------------------------- |
| Backend                 | Python + FastAPI                                  |
| Frontend                | React SPA + HTML5 + CSS3 + Tailwind               |
| Database                | PostgreSQL                                        |
| Database tables         | `users`, `events`, `bookings`                     |
| Authentication          | JWT access token + JWT refresh token              |
| Access token storage    | Frontend in-memory variable (RAM)                 |
| Access token transport  | `Authorization: Bearer <access_token>`            |
| Refresh token storage   | HttpOnly cookie                                   |
| Password hashing        | Argon2id                                          |
| Admin policy            | Maximum one ADMIN account                         |
| Booking                 | Deterministic booking; no random payment failures |
| Idempotency             | Required client-generated UUID `Idempotency-Key`  |
| Request fingerprint     | SHA-256                                           |
| Inventory protection    | PostgreSQL transaction and event-row locking      |
| Event update protection | Optimistic locking through `version`              |
| Development methodology | Test-Driven Development (Red-Green-Refactor)      |
| Version control         | Fresh Git repository and descriptive commits      |

## 3. Database schema reference

The following are the exact approved table and column names. Implementation must not silently rename them.

### 3.1 `users`

| Column          | PostgreSQL type | Constraints                                                                 |
| --------------- | --------------- | --------------------------------------------------------------------------- |
| `id`            | UUID            | Primary key, default `gen_random_uuid()`                                    |
| `name`          | VARCHAR(100)    | NOT NULL                                                                    |
| `email`         | VARCHAR(255)    | NOT NULL, case-insensitive unique                                           |
| `password_hash` | TEXT            | NOT NULL; Argon2id hash                                                     |
| `role`          | VARCHAR(10)     | NOT NULL, default `USER`, allowed values `USER`, `ADMIN`, maximum one ADMIN |
| `created_at`    | TIMESTAMPTZ     | NOT NULL, default `NOW()`                                                   |
| `updated_at`    | TIMESTAMPTZ     | NOT NULL, default `NOW()`                                                   |

### 3.2 `events`

| Column            | PostgreSQL type | Constraints                              |
| ----------------- | --------------- | ---------------------------------------- |
| `id`              | UUID            | Primary key, default `gen_random_uuid()` |
| `event_code`      | VARCHAR(50)     | NOT NULL, UNIQUE                         |
| `name`            | VARCHAR(200)    | NOT NULL                                 |
| `venue`           | VARCHAR(200)    | NOT NULL                                 |
| `category`        | VARCHAR(100)    | NOT NULL, one of `Movies`, `Sports`, `Music Concerts`, `Conference` |
| `start_at`        | TIMESTAMPTZ     | NOT NULL                                 |
| `end_at`          | TIMESTAMPTZ     | NOT NULL, `end_at > start_at`            |
| `ticket_price`    | INTEGER         | NOT NULL, `ticket_price >= 0`            |
| `total_seats`     | INTEGER         | NOT NULL, between 1 and 500              |
| `available_seats` | INTEGER         | NOT NULL, between 0 and `total_seats`    |
| `version`         | INTEGER         | NOT NULL, default 1, minimum 1           |
| `created_at`      | TIMESTAMPTZ     | NOT NULL, default `NOW()`                |
| `updated_at`      | TIMESTAMPTZ     | NOT NULL, default `NOW()`                |
| `deleted_at`      | TIMESTAMPTZ     | Nullable; used for soft deletion         |

### 3.3 `bookings`

| Column            | PostgreSQL type | Constraints                                                            |
| ----------------- | --------------- | ---------------------------------------------------------------------- |
| `id`              | UUID            | Primary key, default `gen_random_uuid()`                               |
| `user_id`         | UUID            | NOT NULL, FK to `users(id)`, ON DELETE RESTRICT                        |
| `event_id`        | UUID            | NOT NULL, FK to `events(id)`, ON DELETE RESTRICT                       |
| `tickets`         | INTEGER         | NOT NULL, minimum 1                                                    |
| `unit_price`      | INTEGER         | NOT NULL, minimum 0; price snapshot                                    |
| `total_price`     | BIGINT          | NOT NULL, computed by FastAPI; `CHECK (total_price = unit_price::BIGINT * tickets)` |
| `status`          | VARCHAR(15)     | NOT NULL, default `CONFIRMED`, allowed values `CONFIRMED`, `CANCELLED` |
| `booked_at`       | TIMESTAMPTZ     | NOT NULL, default `NOW()`                                              |
| `cancelled_at`    | TIMESTAMPTZ     | Nullable; consistent with booking status                               |
| `idempotency_key` | UUID            | NOT NULL, unique per `(user_id, idempotency_key)`                      |
| `request_hash`    | VARCHAR(64)     | NOT NULL; SHA-256 fingerprint                                          |

**Database implementation rule:** Constraints, indexes, generated columns, triggers, extensions and exclusion constraints must be documented in the Final Database Specification before implementation. This table reference does not authorize changing the approved column names or types.

---

# 4. Original assessment and approved design requirements

## REQ-01 — RESTful Backend & Persistent Database

**Source:** Assessment
**Priority:** Mandatory — Assessment

**Description:** Build a RESTful FastAPI backend connected to a real PostgreSQL database. In-memory storage must not be used as the application database.

**Planned implementation:**

- FastAPI application and REST API.
- PostgreSQL database connection and configuration.
- SQLAlchemy database access.
- Alembic migrations.
- Approved `users`, `events` and `bookings` tables.

**Acceptance criteria:**

1. The application connects successfully to PostgreSQL.
2. Database migrations create the approved schema.
3. Application data survives application restarts.
4. Database relationships and constraints are enforced.
5. The application does not rely on in-memory storage for persistent business data.

**TDD test cases:**

- `TC-DB-01`: Database migration creates the schema.
- `TC-DB-02`: User data persists across application restarts.
- `TC-DB-03`: Event data persists across application restarts.
- `TC-DB-04`: Booking data persists across application restarts.
- `TC-DB-05`: Foreign-key constraints reject invalid references.

**Planned implementation part:** Part 2 — Database Foundation
**Status:** Specified — Not Implemented

---

## REQ-02 — User Registration

**Source:** Assessment + Approved Design
**Priority:** Mandatory — Assessment

**Description:** Users can register with their name, email and password. Public registration must always create a `USER` account.

**Planned implementation:**

- `POST /api/auth/register`
- Authentication service.
- `users` table.
- Argon2id password hashing.
- Case-insensitive email uniqueness.

**Acceptance criteria:**

1. Valid registration creates a user.
2. Passwords are stored only as Argon2id hashes.
3. Raw passwords and `password_hash` are never returned.
4. Email uniqueness is case-insensitive.
5. Duplicate email registration is rejected.
6. Public registration ignores any client-supplied role and creates `USER`.
7. Public registration cannot create an ADMIN.

**TDD test cases:**

- `TC-AUTH-01`: Register a valid user.
- `TC-AUTH-02`: Reject an existing email.
- `TC-AUTH-03`: Reject duplicate email with different letter casing.
- `TC-AUTH-04`: Verify stored password is an Argon2id hash.
- `TC-AUTH-05`: Ignore a client-supplied ADMIN role.
- `TC-AUTH-06`: Ensure password hash is absent from registration response.

**Planned implementation part:** Part 3 — Authentication & Authorization
**Status:** Specified — Not Implemented

---

## REQ-03 — JWT Login & Authentication

**Source:** Assessment + Approved Design
**Priority:** Mandatory — Assessment

**Description:** Authenticate users using JWT access and refresh tokens.

**Planned implementation:**

- `POST /api/auth/login`
- `POST /api/auth/refresh`
- `POST /api/auth/logout`
- JWT creation and verification.
- Argon2id password verification.
- Frontend authentication state management.

**Approved token design:**

| Aspect           | Access token                           | Refresh token                                     |
| ---------------- | -------------------------------------- | ------------------------------------------------- |
| Lifespan         | 15 minutes                             | 7 days                                            |
| Frontend storage | In-memory variable (RAM)               | HttpOnly cookie                                   |
| Transport        | `Authorization: Bearer <access_token>` | Automatically sent by browser to refresh endpoint |
| Purpose          | Authorize API requests                 | Issue new access tokens                           |

**Acceptance criteria:**

1. Valid credentials generate an access token and refresh token.
2. Access token is returned to the client.
3. Refresh token is set in an HttpOnly cookie.
4. Refresh token is never stored in localStorage.
5. Access token is stored in frontend memory.
6. Protected endpoints verify the access JWT.
7. Missing, invalid or expired access tokens cannot authorize protected requests.
8. When access expires, the frontend automatically calls the refresh endpoint.
9. A valid refresh token results in a newly issued access token.
10. The frontend replaces its expired access token in memory.
11. Failed or expired refresh authentication results in logout and requires login again.
12. Browser reload can restore authentication by obtaining a new access token through the refresh endpoint.
13. Password hashes and refresh-token values are never exposed in ordinary API response bodies.
14. CSRF protection applies only to cookie-authenticated state-changing endpoints (`POST /api/auth/refresh` and `POST /api/auth/logout`).
15. Logout clears the refresh cookie; the frontend drops its in-memory access token.
16. No refresh rotation and no server-side session store are used.

**TDD test cases:**

- `TC-AUTH-07`: Successful login issues both tokens.
- `TC-AUTH-08`: Invalid credentials return unauthorized.
- `TC-AUTH-09`: Access token authorizes a protected route.
- `TC-AUTH-10`: Missing access token is rejected.
- `TC-AUTH-11`: Invalid access token is rejected.
- `TC-AUTH-12`: Expired access token is rejected by protected endpoint.
- `TC-AUTH-13`: Valid refresh cookie generates a new access token.
- `TC-AUTH-14`: Expired refresh token results in authentication failure.
- `TC-AUTH-15`: Invalid or missing refresh token results in authentication failure.
- `TC-AUTH-16`: Refresh token is set with HttpOnly cookie attributes.
- `TC-AUTH-17`: Access token is not persisted in localStorage.
- `TC-AUTH-18`: Multiple simultaneous refresh attempts are coordinated by the frontend.
- `TC-AUTH-19`: Authentication can be restored after browser reload using refresh.

**Planned implementation part:** Part 3 — Authentication & Authorization
**Status:** Core behavior specified; detailed security parameters documented in [auth-security.md](auth-security.md).

---

## REQ-04 — Single Admin Policy

**Source:** Approved Design
**Priority:** Mandatory — Approved Design

**Description:** The system must permit a maximum of one ADMIN account.

**Planned implementation:**

- Controlled admin bootstrap/seed procedure.
- `users.role`.
- PostgreSQL partial unique index enforcing at most one ADMIN.

**Acceptance criteria:**

1. At most one ADMIN account can exist.
2. Public registration cannot create an ADMIN.
3. A second ADMIN insertion is rejected by the database.
4. Only the ADMIN can access administrator endpoints.
5. USER accounts receive `403 Forbidden` when attempting administrator operations.
6. Admin credentials are configured securely during bootstrap.

**TDD test cases:**

- `TC-ADM-01`: Bootstrap creates the ADMIN account.
- `TC-ADM-02`: Second ADMIN account is rejected by database constraint.
- `TC-ADM-03`: Public registration cannot create ADMIN.
- `TC-ADM-04`: USER cannot create events.
- `TC-ADM-05`: USER cannot update or delete events.
- `TC-ADM-06`: USER cannot add seats.

**Planned implementation part:** Part 3 — Authentication & Authorization
**Status:** Specified — Not Implemented

---

## REQ-05 — Create Event (Admin Only)

**Source:** Assessment + Approved Design
**Priority:** Mandatory — Assessment

**Description:** ADMIN can create events with all required event details.

**Planned implementation:**

- `POST /api/events`
- Event API and service layer.
- `events` table.
- Event validation and database constraints.

**Acceptance criteria:**

1. Only ADMIN can create events.
2. Every event has a unique `event_code`.
3. Required fields are validated.
4. `end_at` must be later than `start_at`.
5. Event start must be in the future when creating an event.
6. `ticket_price` must be a non-negative integer.
7. `total_seats` must be between 1 and 500.
8. `available_seats` is initialized to `total_seats`.
9. `version` is initialized to 1.
10. Duplicate event codes are rejected.
11. Invalid event data is rejected without creating a partial record.

**TDD test cases:**

- `TC-EVT-01`: ADMIN creates a valid event.
- `TC-EVT-02`: USER cannot create an event.
- `TC-EVT-03`: Duplicate event code is rejected.
- `TC-EVT-04`: Reject `end_at <= start_at`.
- `TC-EVT-05`: Reject past event start time.
- `TC-EVT-06`: Reject capacity outside 1–500.
- `TC-EVT-07`: Reject negative ticket price.
- `TC-EVT-08`: Initialize `available_seats` and `version` correctly.

**Planned implementation part:** Part 4 — Event Management
**Status:** Specified — Not Implemented

---

## REQ-06 — No Venue Time Overlap

**Source:** Approved Design
**Priority:** Mandatory — Approved Design

**Description:** Active events at the same normalized venue must not overlap in time.

**Planned implementation:**

- PostgreSQL GIST exclusion constraint.
- `btree_gist` extension where required.
- Event scheduling validation.
- Soft-deletion-aware overlap protection.

**Acceptance criteria:**

1. Active events with overlapping time ranges at the same normalized venue are rejected.
2. The event time interval uses `[start_at, end_at)`.
3. Back-to-back events are allowed.
4. Events at different venues can overlap.
5. Soft-deleted events do not occupy an active venue/time slot.
6. Concurrent attempts to create overlapping events cannot both succeed.
7. Conflict responses use `409 Conflict`.

**TDD test cases:**

- `TC-EVT-09`: Reject overlapping events at the same venue.
- `TC-EVT-10`: Allow back-to-back events.
- `TC-EVT-11`: Allow overlapping events at different venues.
- `TC-EVT-12`: Allow a new event after the conflicting event is soft-deleted.
- `TC-EVT-13`: Concurrent overlapping event creation is prevented by the database.

**Planned implementation part:** Part 4 — Event Management
**Status:** Specified — Not Implemented

---

## REQ-07 — List & Search Upcoming Events

**Source:** Assessment
**Priority:** Mandatory — Assessment

**Description:** Users can view upcoming events and search/filter by the supported event fields.

**Planned implementation:**

- `GET /api/events`
- `GET /api/events/search`
- Event query service.
- React event dashboard.

**Acceptance criteria:**

1. Upcoming active events are listed.
2. Soft-deleted events are excluded from active public listings.
3. Search supports event name and venue.
4. Filtering supports category.
5. Filtering supports date range.
6. Filtering supports price range.
7. Search results match all supplied filters.
8. Empty results are returned correctly.
9. Search and list operations do not modify inventory.

**TDD test cases:**

- `TC-EVT-14`: List upcoming active events.
- `TC-EVT-15`: Exclude soft-deleted events.
- `TC-EVT-16`: Search by event name.
- `TC-EVT-17`: Search by venue.
- `TC-EVT-18`: Filter by category.
- `TC-EVT-19`: Filter by date range.
- `TC-EVT-20`: Filter by price range.
- `TC-EVT-21`: Combine multiple filters.
- `TC-EVT-22`: Return empty search results correctly.

**Planned implementation part:** Part 4 — Event Management
**Status:** Specified — Not Implemented

---

## REQ-08 — Update Event & Optimistic Locking

**Source:** Assessment + Approved Design
**Priority:** Mandatory — Assessment

**Description:** ADMIN can update event details before the event starts. Optimistic locking prevents stale updates.

**Planned implementation:**

- `PUT /api/events/{event_id}`
- Event service.
- `events.version`.
- Expected-version validation.

**Acceptance criteria:**

1. Only ADMIN can update an event.
2. Updates are allowed only before the event starts.
3. The client provides the expected version.
4. An update succeeds only when the expected version matches the current database version.
5. Successful updates increment `version`.
6. Stale updates return `409 Conflict`.
7. Started events cannot be updated.
8. Venue/time changes must satisfy the venue-overlap constraint.
9. Existing booking `unit_price` snapshots remain unchanged when the event's `ticket_price` changes.
10. Current event details remain available in booking history.

**TDD test cases:**

- `TC-EVT-23`: ADMIN updates an event successfully.
- `TC-EVT-24`: USER cannot update an event.
- `TC-EVT-25`: Successful update increments version.
- `TC-EVT-26`: Stale expected version returns `409`.
- `TC-EVT-27`: Two concurrent updates using the same version cannot both succeed.
- `TC-EVT-28`: Reject update after event start.
- `TC-EVT-29`: Reject an update causing venue/time overlap.
- `TC-EVT-30`: Existing booking price snapshot remains unchanged after event price update.

**Planned implementation part:** Part 4 — Event Management
**Status:** Specified — Not Implemented

---

## REQ-09 — Soft-Delete Event (Admin Only)

**Source:** Assessment + Approved Design
**Priority:** Mandatory — Assessment

**Description:** ADMIN can delete an event using soft deletion, preserving historical booking records.

**Planned implementation:**

- `DELETE /api/events/{event_id}`
- Event service.
- `events.deleted_at`.

**Acceptance criteria:**

1. Only ADMIN can delete an event.
2. Deletion of an event that has not started sets `deleted_at`.
3. The event row is retained in PostgreSQL.
4. Related booking records remain intact.
5. Soft-deleted events are excluded from active event listings.
6. Soft-deleted events no longer occupy an active venue/time slot.
7. An event cannot be deleted after it starts.
8. Repeated deletion is handled consistently without corrupting data.
9. All `CONFIRMED` bookings for the event are cancelled and their `tickets` restored to `available_seats`.
10. A second delete returns `404`.

**TDD test cases:**

- `TC-EVT-31`: ADMIN soft-deletes a future event.
- `TC-EVT-32`: USER cannot delete an event.
- `TC-EVT-33`: Event row remains after soft deletion.
- `TC-EVT-34`: Booking history remains after event deletion.
- `TC-EVT-35`: Soft-deleted event is excluded from public listing.
- `TC-EVT-36`: Venue/time slot becomes available.
- `TC-EVT-37`: Reject deletion after event start.
- `TC-EVT-38`: Repeated deletion is handled safely.
- `TC-EVT-39`: Deleting an event cancels all its `CONFIRMED` bookings.
- `TC-EVT-40`: Deleting an event restores booked seats exactly once.
- `TC-EVT-41`: Booking history remains after event cancellation.
- `TC-EVT-42`: A second delete returns `404`.

**Planned implementation part:** Part 4 — Event Management
**Status:** Specified — Not Implemented

---

## REQ-10 — Add Seats (Admin Only)

**Source:** Assessment + Approved Design
**Priority:** Mandatory — Assessment

**Description:** ADMIN can increase event capacity before the event starts.

**Planned implementation:**

- `POST /api/events/{event_id}/add-seats`
- Seat management service.
- PostgreSQL event-row locking.
- `events.total_seats`, `events.available_seats` and `events.version`.

**Acceptance criteria:**

1. Only ADMIN can add seats.
2. Seat additions must be positive whole numbers.
3. The event must not have started.
4. The resulting `total_seats` cannot exceed 500.
5. `total_seats` increases by the added quantity.
6. `available_seats` increases by the added quantity.
7. `version` increments after a successful update.
8. Changes are performed atomically under the approved event-row locking strategy.
9. Failed operations do not partially update inventory.

**TDD test cases:**

- `TC-SEAT-01`: ADMIN adds seats successfully.
- `TC-SEAT-02`: USER cannot add seats.
- `TC-SEAT-03`: Reject zero or negative seat additions.
- `TC-SEAT-04`: Reject capacity exceeding 500.
- `TC-SEAT-05`: Reject additions after event start.
- `TC-SEAT-06`: Successful addition updates total and available seats.
- `TC-SEAT-07`: Concurrent add-seats and booking operations are serialized.
- `TC-SEAT-08`: Failed seat addition leaves inventory unchanged.

**Planned implementation part:** Part 4 — Event Management
**Status:** Specified — Not Implemented

---

## REQ-11 — Book Tickets & Atomic Seat Deduction

**Source:** Assessment + Approved Design
**Priority:** Mandatory — Assessment

**Description:** An authenticated USER can book one or more tickets for an active event that has not started and has sufficient inventory.

**Planned implementation:**

- `POST /api/events/{event_id}/book`
- Booking service.
- `bookings` table.
- Event-row locking.
- PostgreSQL transaction.
- FastAPI-computed `total_price` (inserted by the application; DB check enforces consistency).

**API compatibility:** The assessment specifies a request body such as `{ "tickets": 2 }`. The approved request field and database column are both `tickets`.

**Acceptance criteria:**

1. The requester must be authenticated as USER.
2. The event must exist and not be soft-deleted.
3. The event must not have started.
4. The requested ticket quantity must be a whole number of at least 1.
5. Requested quantity cannot exceed `available_seats`.
6. `available_seats` decreases by the booked quantity.
7. A successful booking creates a `CONFIRMED` booking.
8. `unit_price` snapshots the event's `ticket_price` at booking time.
9. FastAPI computes `total_price = unit_price × tickets` and inserts it; the database enforces `CHECK (total_price = unit_price::BIGINT * tickets)`.
10. Booking insertion and inventory deduction happen in one transaction.
11. Failed booking attempts do not alter inventory.
12. Valid bookings succeed when all validation and inventory checks pass; no artificial random payment failure is introduced.

**TDD test cases:**

- `TC-BKG-01`: Successfully book valid tickets.
- `TC-BKG-02`: Reject ticket quantity below 1.
- `TC-BKG-03`: Reject invalid fractional ticket quantity.
- `TC-BKG-04`: Reject insufficient inventory.
- `TC-BKG-05`: Reject booking after event start.
- `TC-BKG-06`: Reject booking for a soft-deleted event.
- `TC-BKG-07`: Verify `available_seats` decreases correctly.
- `TC-BKG-08`: Verify `unit_price` is snapshotted.
- `TC-BKG-09`: Verify computed `total_price = unit_price × tickets`.
- `TC-BKG-10`: Verify failed booking leaves inventory unchanged.
- `TC-BKG-11`: Verify transaction rollback if booking insertion fails.

**Planned implementation part:** Part 5 — Booking & Idempotency
**Status:** Specified — Not Implemented

---

## REQ-12 — Concurrent Booking Protection

**Source:** Approved Design
**Priority:** Mandatory — Approved Design

**Description:** Concurrent booking requests must not oversell an event.

**Planned implementation:**

- PostgreSQL `READ COMMITTED` transactions.
- `SELECT ... FOR UPDATE` on the event row.
- Consistent event-before-booking lock order for operations involving both.
- Atomic booking and inventory updates.

**Acceptance criteria:**

1. Booking requests for the same event serialize through the event-row lock.
2. Each booking revalidates inventory after obtaining the lock.
3. Successful bookings never reduce inventory below zero.
4. Total confirmed ticket quantity cannot exceed event capacity.
5. Booking and add-seats operations use the same event lock.
6. Cancellation and booking operations follow the approved consistent lock order.
7. Transaction failure rolls back related changes.
8. Concurrency tests use real PostgreSQL.

**TDD test cases:**

- `TC-CONC-01`: Two users compete for the last available seats.
- `TC-CONC-02`: Multiple concurrent bookings cannot oversell.
- `TC-CONC-03`: Concurrent booking and seat addition are serialized.
- `TC-CONC-04`: Concurrent booking and cancellation preserve inventory.
- `TC-CONC-05`: Failed concurrent transactions do not leave partial inventory changes.
- `TC-CONC-06`: Lock order is consistent for event and booking operations.

**Planned implementation part:** Part 5 — Booking & Idempotency
**Status:** Specified — Not Implemented

---

## REQ-13 — Idempotent Booking Retries

**Source:** Approved Design + Product Owner Approval
**Priority:** Mandatory — Approved Design

**Description:** Every booking request requires a client-generated UUID `Idempotency-Key` to prevent duplicate bookings during retries.

**Planned implementation:**

- Required `Idempotency-Key` request header.
- `bookings.idempotency_key`.
- `bookings.request_hash`.
- Unique constraint on `(user_id, idempotency_key)`.
- SHA-256 canonical request fingerprint.
- Transactional duplicate-request handling.

**Acceptance criteria:**

1. Every booking request must contain a valid UUID idempotency key.
2. The request fingerprint is generated using SHA-256 from the canonical booking request, including the authenticated user, event and ticket quantity.
3. Same user + same key + same request fingerprint returns the original successful booking result.
4. A matching retry does not create another booking.
5. A matching retry does not deduct inventory again.
6. Same user + same key + different request fingerprint returns `409 Conflict`.
7. Concurrent identical requests using the same key create only one booking.
8. Failed transactions roll back both the idempotency claim and business changes.
9. A later retry after a failed transaction can be evaluated again.
10. The frontend reuses the same key when retrying the same logical booking.
11. A new logical booking attempt uses a new key.
12. Idempotency enforcement is scoped per user.

**TDD test cases:**

- `TC-IDEM-01`: Same key and same payload replay the original booking.
- `TC-IDEM-02`: Same key and different payload return `409`.
- `TC-IDEM-03`: Missing idempotency key is rejected.
- `TC-IDEM-04`: Invalid UUID key is rejected.
- `TC-IDEM-05`: Concurrent identical requests create one booking.
- `TC-IDEM-06`: Concurrent duplicate requests deduct inventory only once.
- `TC-IDEM-07`: Failed transaction rolls back idempotency claim.
- `TC-IDEM-08`: Retry after failed transaction is evaluated again.
- `TC-IDEM-09`: Different users can use the same UUID key independently.
- `TC-IDEM-10`: Frontend reuses the key for a retry of the same booking.

**Planned implementation part:** Part 5 — Booking & Idempotency
**Status:** Approved — Specification to be implemented

---

## REQ-14 — View My Bookings with Live Event Details

**Source:** Assessment + Approved Design
**Priority:** Mandatory — Assessment

**Description:** An authenticated user can view their own bookings, including original price information and current event details.

**Planned implementation:**

- `GET /api/bookings/me`
- Booking query service.
- Join between `bookings` and `events`.
- React My Bookings page.

**Acceptance criteria:**

1. Only authenticated users can access the endpoint.
2. A user sees only their own bookings.
3. `tickets`, `unit_price` and `total_price` reflect the original booking.
4. Current event name, venue, `start_at` and `end_at` are returned.
5. Event price changes do not modify existing booking price snapshots.
6. Booking status is returned correctly.
7. Historical bookings remain accessible even if an event is soft-deleted.

**TDD test cases:**

- `TC-BKG-12`: User sees their own bookings.
- `TC-BKG-13`: User cannot access another user's booking data.
- `TC-BKG-14`: Original price snapshot is preserved.
- `TC-BKG-15`: Updated event details are reflected in booking results.
- `TC-BKG-16`: Cancelled booking appears with its correct status.
- `TC-BKG-17`: Booking history remains available after event soft deletion.

**Planned implementation part:** Part 6 — Booking History & Cancellation
**Status:** Specified — Not Implemented

---

## REQ-15 — Cancel Booking & Restore Seats

**Source:** Assessment + Approved Design
**Priority:** Mandatory — Assessment

**Description:** Only the user who made a booking can cancel it before the event starts.

**Planned implementation:**

- `POST /api/bookings/{booking_id}/cancel`
- Cancellation service.
- PostgreSQL transaction.
- Event-row lock followed by booking-row lock.
- `bookings.status` and `bookings.cancelled_at`.

**Acceptance criteria:**

1. Only the booking owner can cancel a booking.
2. Only `CONFIRMED` bookings can be cancelled.
3. Cancellation is allowed only before event start.
4. Booking status changes to `CANCELLED`.
5. `cancelled_at` is populated consistently with the status.
6. `tickets` is restored to `events.available_seats`.
7. Booking status change and inventory restoration happen atomically.
8. A booking cannot be cancelled twice.
9. Concurrent cancellation attempts cannot restore inventory twice.
10. Non-owner access does not disclose another user's booking; return the agreed not-found response.

**TDD test cases:**

- `TC-CAN-01`: Owner successfully cancels a booking.
- `TC-CAN-02`: Cancellation restores available seats.
- `TC-CAN-03`: Double cancellation returns `409`.
- `TC-CAN-04`: Non-owner cancellation returns `404`.
- `TC-CAN-05`: Cancellation after event start is rejected.
- `TC-CAN-06`: Cancellation of an already cancelled booking is rejected.
- `TC-CAN-07`: Concurrent cancellation restores seats exactly once.
- `TC-CAN-08`: Failed cancellation rolls back all related changes.
- `TC-CAN-09`: Booking and cancellation concurrency preserves inventory.

**Planned implementation part:** Part 6 — Booking History & Cancellation
**Status:** Specified — Not Implemented

---

## REQ-16 — React SPA UI & Role Controls

**Source:** Assessment
**Priority:** Mandatory — Assessment

**Description:** Build a responsive React single-page application using HTML5, CSS3 and Tailwind.

**Planned implementation:**

- React application.
- Authentication forms.
- Event dashboard and search/filter controls.
- Booking interface.
- My Bookings page.
- Admin event-management interface.
- Frontend route and role protection.

**Acceptance criteria:**

1. Registration and login forms work.
2. Upcoming events are displayed.
3. Event search and filters work.
4. Users can select ticket quantities and book tickets.
5. Book button is disabled when an event is sold out or has started.
6. My Bookings shows the authenticated user's bookings.
7. Eligible bookings have a cancellation action.
8. Admin users can create, update, delete events and add seats.
9. USER accounts cannot access admin controls.
10. UI reflects backend validation and business errors.
11. Access token is kept in memory, not localStorage.
12. Refresh authentication works after browser reload.
13. The application is responsive and usable on supported screen sizes.

**TDD test cases:**

- `TC-UI-01`: Registration form validation.
- `TC-UI-02`: Login form validation.
- `TC-UI-03`: Event dashboard displays upcoming events.
- `TC-UI-04`: Event search and filters work.
- `TC-UI-05`: Book button disabled for sold-out events.
- `TC-UI-06`: Book button disabled for started events.
- `TC-UI-07`: Booking form submits the correct ticket quantity.
- `TC-UI-08`: My Bookings displays only the user's bookings.
- `TC-UI-09`: Eligible cancellation action is displayed.
- `TC-UI-10`: Admin controls appear only for ADMIN.
- `TC-UI-11`: Authentication refresh works after reload.
- `TC-UI-12`: API errors are displayed clearly.

**Planned implementation part:** Part 7 — React Frontend
**Status:** Specified — Not Implemented

---

## REQ-17 — TDD Workflow & Git History

**Source:** Assessment
**Priority:** Mandatory — Assessment

**Description:** Follow Red-Green-Refactor and maintain a fresh Git repository with frequent, descriptive commits.

**Planned implementation:**

- Fresh Git repository.
- Backend pytest suite.
- Frontend Vitest and React Testing Library.
- PostgreSQL integration and concurrency tests.
- Descriptive Git commit history.

**Acceptance criteria:**

1. A new repository is created specifically for this assessment.
2. Its first commit is dated after receipt of the assessment.
3. Existing unrelated assessment repositories are not reused.
4. Tests are written before corresponding production functionality.
5. RED → GREEN → REFACTOR progression is demonstrable.
6. Commits are frequent and have descriptive messages.
7. Tests cover success cases, validation failures, authorization and concurrency.
8. Test reports are generated for submission.
9. AI-assisted commits include the required co-author trailer.

**TDD test cases:**

- `TC-PROC-01`: Verify fresh repository and initial commit date.
- `TC-PROC-02`: Review commit history for test-first progression.
- `TC-PROC-03`: Run backend automated test suite.
- `TC-PROC-04`: Run frontend automated test suite.
- `TC-PROC-05`: Verify integration and concurrency test execution.
- `TC-PROC-06`: Verify test report generation.
- `TC-PROC-07`: Verify AI co-author trailers on AI-assisted commits.

**Planned implementation part:** Part 1 onward — Throughout Development
**Status:** Planning and specification

---

## REQ-18 — AI Transparency & Submission Artifacts

**Source:** Assessment + Product Owner Approval
**Priority:** Mandatory — Assessment

**Description:** Maintain transparent AI usage documentation and include all required submission artifacts.

**Planned implementation:**

- Git commit messages.
- `prompts/` directory.
- `README.md`.
- Test reports.
- Screenshots.
- Public GitHub repository or Git bundle.

**Acceptance criteria:**

1. Every AI-assisted commit includes an AI co-author trailer.
2. README contains a detailed section titled exactly `My AI Usage`.
3. README identifies the AI tools used.
4. README explains how each tool was used.
5. README contains a reflection on AI's impact on the workflow.
6. Complete AI conversation histories are stored in `prompts/` or supplied as public share links.
7. Original exported conversation histories remain unmodified.
8. All assessment sessions are included.
9. Credentials and permitted sensitive local information may be redacted.
10. README contains project explanation and local setup instructions.
11. README includes screenshots of the completed application.
12. A test report is included.
13. A public Git repository or verified Git bundle is available for submission.

**TDD/test cases:**

- `TC-SUB-01`: Verify README contains all mandatory sections.
- `TC-SUB-02`: Verify `My AI Usage` section.
- `TC-SUB-03`: Verify prompt history completeness.
- `TC-SUB-04`: Verify prompt exports are unmodified apart from permitted redactions.
- `TC-SUB-05`: Verify AI co-author trailers.
- `TC-SUB-06`: Verify screenshots and test report are included.
- `TC-SUB-07`: Verify Git bundle integrity if using bundle submission.

**Planned implementation part:** Part 10 — Submission Preparation
**Status:** Planning and specification

---

## REQ-19 — Live Deployment

**Source:** Assessment — Optional Brownie Points
**Priority:** Important — Additional Submission Goal

**Description:** Deploy the completed application and provide a working live application link.

**Planned implementation:**

- React frontend hosting.
- FastAPI backend hosting.
- Managed PostgreSQL hosting.
- Production environment configuration.
- CI/CD deployment workflow.
- Deployment smoke tests.

**Acceptance criteria:**

1. Frontend is accessible through its deployment URL.
2. Backend is accessible through its API URL.
3. Frontend successfully communicates with the deployed backend.
4. Production database is connected.
5. Required environment variables and secrets are configured securely.
6. Authentication and cookie behavior work in production.
7. CORS and CSRF protections are configured for the deployed frontend.
8. Core application flows pass production smoke tests.
9. Live deployment URL is included in the README or submission.

**TDD/test cases:**

- `TC-DEP-01`: Frontend deployment smoke test.
- `TC-DEP-02`: Backend health endpoint smoke test.
- `TC-DEP-03`: Frontend-to-backend connectivity test.
- `TC-DEP-04`: Production database connectivity test.
- `TC-DEP-05`: Production registration and login test.
- `TC-DEP-06`: Production booking and cancellation smoke test.

**Planned implementation part:** Part 9 — CI/CD & Deployment
**Status:** Planned — Important project objective, not a mandatory assessment requirement

---

# 5. Additional engineering requirements

The following six requirements are deliberately added after REQ-19. They are engineering quality requirements, not additional requirements claimed to be explicitly stated in the original assessment.

## REQ-20 — Standardized API Error Handling

**Source:** Approved Engineering Design
**Priority:** Mandatory — Approved Design

**Description:** Provide consistent, structured error responses across backend endpoints.

**Planned implementation:**

- FastAPI exception handlers.
- Application-level error definitions.
- Request validation handling.
- Standard error response schema.

**Acceptance criteria:**

1. API errors follow one documented response structure.
2. Every error includes a stable machine-readable code and human-readable message.
3. Optional details are included where useful and safe.
4. Validation errors use HTTP 422.
5. Unauthenticated requests use HTTP 401.
6. Unauthorized role access uses HTTP 403.
7. Missing resources use HTTP 404.
8. Business conflicts use HTTP 409.
9. Internal errors do not expose stack traces, SQL statements, credentials or database internals.
10. Unknown routes and unsupported methods receive appropriate HTTP error responses.

**TDD test cases:**

- `TC-ERR-01`: Validation error uses the standard envelope.
- `TC-ERR-02`: Authentication error uses HTTP 401.
- `TC-ERR-03`: Authorization error uses HTTP 403.
- `TC-ERR-04`: Missing resource uses HTTP 404.
- `TC-ERR-05`: Business conflict uses HTTP 409.
- `TC-ERR-06`: Internal error does not leak sensitive details.
- `TC-ERR-07`: Unknown route and unsupported method are handled consistently.

**Planned implementation part:** Part 1 / Part 3 — API Foundation & Authentication
**Status:** Specified — Not Implemented

---

## REQ-21 — Authentication Security & CSRF Protection

**Source:** Approved Engineering Design
**Priority:** Mandatory — Approved Design

**Description:** Secure JWT authentication, refresh cookies and browser-originated state-changing requests.

**Planned implementation:**

- JWT validation.
- HttpOnly refresh cookie.
- Secure cookie settings in production.
- CORS allowlist.
- CSRF protection for cookie-authenticated operations.
- Refresh endpoint security.

**Acceptance criteria:**

1. Access tokens are verified for signature, expiry, issuer and audience.
2. Access tokens are kept in frontend memory.
3. Refresh tokens are stored in HttpOnly cookies.
4. Refresh tokens are not exposed to frontend JavaScript.
5. Production refresh cookies use Secure and an appropriate SameSite policy.
6. State-changing requests that rely on cookies receive CSRF protection.
7. CORS allows only configured frontend origins.
8. Invalid or expired refresh tokens cannot issue access tokens.
9. Authentication and authorization are enforced on protected endpoints.
10. ADMIN privileges are determined from trusted server-side authorization data, not blindly accepted from client input or unverified token claims.

**TDD test cases:**

- `TC-SEC-01`: Reject invalid JWT signature.
- `TC-SEC-02`: Reject expired access JWT.
- `TC-SEC-03`: Reject incorrect issuer or audience.
- `TC-SEC-04`: Verify refresh cookie security attributes.
- `TC-SEC-05`: Reject invalid CSRF token.
- `TC-SEC-06`: Reject unapproved browser origin.
- `TC-SEC-07`: Verify protected endpoints enforce role permissions.
- `TC-SEC-08`: Verify refresh token is inaccessible to frontend JavaScript.

**Planned implementation part:** Part 3 — Authentication & Authorization
**Status:** Core design approved; detailed security parameters documented in [auth-security.md](auth-security.md)

---

## REQ-22 — Transaction Integrity & Rollback

**Source:** Approved Engineering Design
**Priority:** Mandatory — Approved Design

**Description:** All related business and inventory changes must be atomic.

**Planned implementation:**

- SQLAlchemy transaction management.
- PostgreSQL transactions.
- Explicit service-level commit and rollback ownership.
- Event and booking row locks where required.

**Acceptance criteria:**

1. Booking creation and seat deduction commit together.
2. If booking creation fails, inventory changes roll back.
3. Cancellation and seat restoration commit together.
4. If cancellation fails, booking status and inventory remain unchanged.
5. Seat additions update capacity and available inventory atomically.
6. Idempotency claim and successful booking outcome share the same transaction.
7. Failed booking transactions do not leave committed idempotency claims.
8. Database errors do not result in partially committed business operations.
9. Transaction handling is owned by application services rather than duplicated across API handlers.

**TDD test cases:**

- `TC-TXN-01`: Booking insertion failure rolls back seat deduction.
- `TC-TXN-02`: Seat update failure rolls back booking creation.
- `TC-TXN-03`: Cancellation failure rolls back seat restoration.
- `TC-TXN-04`: Failed cancellation preserves original booking status.
- `TC-TXN-05`: Failed idempotent booking rolls back its claim.
- `TC-TXN-06`: Seat addition failure leaves capacity unchanged.
- `TC-TXN-07`: Successful transaction commits all related changes.

**Planned implementation part:** Parts 5 and 6 — Booking & Cancellation
**Status:** Specified — Not Implemented

---

## REQ-23 — Automated CI/CD Pipeline

**Source:** Company Evaluation Guidance + Approved Engineering Plan
**Priority:** Important — Additional Engineering

**Description:** Automate code-quality checks and test execution through a CI pipeline.

**Planned implementation:**

- GitHub Actions.
- Backend test workflow.
- Frontend test workflow.
- Linting and formatting.
- Build verification.
- Deployment workflow after successful checks.

**Acceptance criteria:**

1. CI runs on relevant pushes and pull requests.
2. Backend tests execute automatically.
3. Frontend tests execute automatically.
4. Lint and formatting checks execute automatically.
5. Frontend production build is verified.
6. Failed checks prevent the deployment stage.
7. Secrets are stored securely in CI configuration.
8. Deployment is performed only through the approved workflow.

**TDD test cases:**

- `TC-CI-01`: CI starts on a push.
- `TC-CI-02`: CI starts on a pull request.
- `TC-CI-03`: Backend tests execute successfully.
- `TC-CI-04`: Frontend tests execute successfully.
- `TC-CI-05`: Linting and build checks execute.
- `TC-CI-06`: Failed tests prevent deployment.
- `TC-CI-07`: Deployment uses configured secrets securely.

**Planned implementation part:** Part 9 — CI/CD & Deployment
**Status:** Planned — Not Implemented

---

## REQ-24 — Inventory Reconciliation

**Source:** Approved Engineering Safeguard
**Priority:** Important — Additional Engineering

**Description:** Provide a way to detect inconsistencies between event inventory and confirmed booking quantities.

**Planned implementation:**

- PostgreSQL reconciliation query.
- Administrative or operational verification procedure.
- Diagnostic logging/reporting.

**Acceptance criteria:**

1. Reconciliation calculates confirmed booked ticket quantities for each event.

2. The calculated inventory can be compared with `available_seats` and `total_seats`.

3. The expected invariant is:

   `available_seats = total_seats - SUM(tickets for CONFIRMED bookings)`

4. The invariant is evaluated for the relevant event lifecycle and booking status.

5. Soft-deleted events remain available for historical consistency checks.

6. Mismatches are reported for investigation.

7. Reconciliation does not silently modify inventory.

8. Any correction requires a controlled and auditable procedure.

**TDD test cases:**

- `TC-INV-01`: Correct inventory produces no discrepancy.
- `TC-INV-02`: Missing seat deduction is detected.
- `TC-INV-03`: Duplicate seat restoration is detected.
- `TC-INV-04`: Cancelled bookings are excluded from confirmed ticket totals.
- `TC-INV-05`: Historical soft-deleted events are included in appropriate checks.
- `TC-INV-06`: Reconciliation reports discrepancies without modifying inventory.

**Planned implementation part:** Part 8 — Integration & Quality Assurance
**Status:** Planned — Not Implemented

---

## REQ-25 — Production Configuration & Operational Readiness

**Source:** Company Evaluation Guidance + Approved Engineering Plan
**Priority:** Important — Additional Engineering

**Description:** Prepare the application for safe production deployment and operation.

**Planned implementation:**

- Environment-based configuration.
- Secret management.
- Production database configuration.
- HTTPS deployment.
- Logging and health checks.
- Deployment verification.

**Acceptance criteria:**

1. Application secrets are not committed to Git.
2. Environment-specific settings are configured outside source code.
3. Production database credentials are securely configured.
4. Production uses HTTPS.
5. CORS and cookie policies match the deployed environment.
6. Database migrations can be applied to the deployment database.
7. A health endpoint verifies application availability.
8. Application logs do not expose passwords, JWTs or sensitive credentials.
9. Production startup fails clearly when required configuration is missing.
10. Deployment smoke tests verify the core application flows.

**TDD/test cases:**

- `TC-OPS-01`: Required environment variables are validated.
- `TC-OPS-02`: Missing production secrets prevent unsafe startup.
- `TC-OPS-03`: Health endpoint returns expected status.
- `TC-OPS-04`: Logs do not expose authentication secrets.
- `TC-OPS-05`: Production migration executes successfully.
- `TC-OPS-06`: Production configuration uses secure cookie settings.
- `TC-OPS-07`: Deployment smoke tests verify core functionality.

**Planned implementation part:** Parts 1 and 9 — Environment Setup & Deployment
**Status:** Planned — Not Implemented

---

## REQ-26 — Seed Data

**Source:** Product Owner Approval (Part 0)
**Priority:** Mandatory — Approved Design

**Description:** Provide a one-time, idempotent seed script that creates the single ADMIN, demonstration users, categories and events.

**Planned implementation:**

- `python -m app.cli.seed`
- `users`, `events` tables.
- Environment variables for credentials.
- Idempotent inserts (skip existing emails/event codes).

**Acceptance criteria:**

1. Creates exactly one ADMIN.
2. Creates 10 USER accounts.
3. Uses the four categories: `Movies`, `Sports`, `Music Concerts`, `Conference`.
4. Creates 7–10 future events per category (28–40 events).
5. Every event has a unique code, valid capacity (1–500) and non-overlapping venue/time slot.
6. Credentials come from `SEED_ADMIN_EMAIL`, `SEED_ADMIN_PASSWORD`, `SEED_USER_PASSWORD`.
7. Re-running the script does not duplicate users or events.
8. The script is guarded so it is not run accidentally in production.

**TDD test cases:**

- `TC-SEED-01`: Seed creates one ADMIN and ten USERs.
- `TC-SEED-02`: Seed creates the four categories and 7–10 events each.
- `TC-SEED-03`: Seed is idempotent.
- `TC-SEED-04`: Seed uses environment credentials.
- `TC-SEED-05`: Seeded events are in the future with unique codes.

**Planned implementation part:** Part 2 — Database Foundation
**Status:** Specified — Not Implemented

---

# 6. Requirement-to-implementation roadmap

| Implementation part                           | Main requirements                              |
| --------------------------------------------- | ---------------------------------------------- |
| Part 1 — Repository & Development Environment | REQ-17, REQ-20, REQ-25                         |
| Part 2 — Database Foundation                  | REQ-01, REQ-26                                 |
| Part 3 — Authentication & Authorization       | REQ-02, REQ-03, REQ-04, REQ-21                 |
| Part 4 — Event Management                     | REQ-05, REQ-06, REQ-07, REQ-08, REQ-09, REQ-10 |
| Part 5 — Booking & Idempotency                | REQ-11, REQ-12, REQ-13, REQ-22                 |
| Part 6 — Booking History & Cancellation       | REQ-14, REQ-15, REQ-22                         |
| Part 7 — React Frontend                       | REQ-16                                         |
| Part 8 — Integration & Quality Assurance      | REQ-24                                         |
| Part 9 — CI/CD & Deployment                   | REQ-19, REQ-23, REQ-25                         |
| Part 10 — Submission Preparation              | REQ-18                                         |

Requirements REQ-17 and REQ-20 through REQ-22 also apply across multiple implementation parts.

# 7. Status definitions

| Status                         | Meaning                                                                    |
| ------------------------------ | -------------------------------------------------------------------------- |
| Specified — Not Implemented    | Requirement and design are documented, but implementation has not started. |
| Partially Specified            | Some design details remain to be finalized.                                |
| Pending Product Owner Decision | Requires an explicit Product Owner decision.                               |
| Implemented — Tests Pending    | Code exists but relevant verification is incomplete.                       |
| Implemented — Tests Passing    | Implementation and required tests pass.                                    |
| Verified                       | Acceptance criteria have been reviewed and confirmed.                      |

No implementation or test-passing status should be assigned before evidence exists.

# 8. TDD and verification policy

Every implementation requirement must follow:

1. **RED:** Write a meaningful failing test before implementing the functionality.
2. **GREEN:** Implement the smallest appropriate change to make the test pass.
3. **REFACTOR:** Improve design and maintainability while keeping tests passing.

Additional verification rules:

- Use real PostgreSQL for database constraints and transaction/concurrency tests.
- Use backend unit and integration tests.
- Use frontend component and interaction tests.
- Use end-to-end tests for critical user journeys.
- Run the complete regression suite before final submission.
- Keep test results and reports available for review.
- Do not claim high test coverage without an actual test report.

# 9. Assessment and company evaluation alignment

| Evaluation area                | Project response                                                      |
| ------------------------------ | --------------------------------------------------------------------- |
| Functional correctness         | REQ-01 to REQ-16                                                      |
| TDD                            | REQ-17                                                                |
| Clean code and SOLID           | Applied throughout implementation                                     |
| Git discipline                 | REQ-17                                                                |
| AI transparency                | REQ-18                                                                |
| Submission quality             | REQ-18                                                                |
| Live deployment                | REQ-19 — optional assessment deliverable, important project objective |
| API and security quality       | REQ-20 and REQ-21                                                     |
| Transaction and data integrity | REQ-22 and REQ-24                                                     |
| CI/CD                          | REQ-23                                                                |
| Production readiness           | REQ-25                                                                |

The assessment's optional deployment opportunity is deliberately treated as an important project objective, without incorrectly classifying it as a mandatory core assessment requirement.

# 10. Part 0 — Output 1 approval checklist

The following checklist is for the Product Owner's final review.

- [x] REQ-01 to REQ-19 have been reviewed.
- [x] REQ-20 to REQ-26 have been added at the end.
- [x] Original requirement IDs have been preserved.
- [x] Exact database table and column names have been retained.
- [x] Argon2id is the selected password-hashing algorithm.
- [x] Maximum one ADMIN account is enforced.
- [x] Access JWT is stored in frontend memory.
- [x] Refresh JWT is stored in an HttpOnly cookie.
- [x] Automatic access-token refresh is included.
- [x] Logout occurs when refresh fails or expires.
- [x] Idempotency behavior matches the approved decision.
- [x] Concurrent inventory operations are covered by tests.
- [x] AI usage and raw prompt-history submission requirements are included.
- [x] Live deployment is classified as optional in the assessment but important in the project plan.
- [x] Requirements are mapped to implementation parts and test cases.
- [x] No implementation status is falsely reported as completed.

## 11. Approval

**Product Owner decision:**

- [x] Approved — Output 1 is closed.
- [ ] Approved with corrections — changes are required before closure.
- [ ] Not approved — further revision is required.

**Approval date:** 2026-12-12

**Product Owner comments:** Approved in Part 0; amendments recorded in [decisions.md](decisions.md) and [part-0-signoff.md](part-0-signoff.md).

---

**End of Output 1 — Requirements Traceability Matrix**
