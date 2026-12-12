# Database Design

**Authoritative source:** `DDD.md` (Final Database Specification) and `RTM.md`
§3. This file is the implementation-facing summary; if they disagree with
`DDD.md`, `DDD.md` wins.

PostgreSQL is the source of truth for inventory and time-sensitive rules.

---

## 1. Extensions

| Extension | Purpose |
|---|---|
| `pgcrypto` | `gen_random_uuid()` |
| `btree_gist` | GIST equality operators for the venue exclusion constraint |

---

## 2. Tables

### 2.1 `users`

| Column | Type | Constraints |
|---|---|---|
| `id` | `uuid` | PK, default `gen_random_uuid()` |
| `name` | `varchar(100)` | NOT NULL |
| `email` | `varchar(255)` | NOT NULL, case-insensitive unique |
| `password_hash` | `text` | NOT NULL, Argon2id |
| `role` | `varchar(10)` | NOT NULL, default `USER`, `USER`/`ADMIN`, max one `ADMIN` |
| `created_at` | `timestamptz` | NOT NULL, default `now()` |
| `updated_at` | `timestamptz` | NOT NULL, default `now()` |

Constraints:
- unique index on `lower(email)`;
- partial unique index on `(role) WHERE role = 'ADMIN'` (maximum one admin);
- `CHECK (role IN ('USER','ADMIN'))`.

No `is_active`, no `token_version` (stateless JWT design).

### 2.2 `events`

| Column | Type | Constraints |
|---|---|---|
| `id` | `uuid` | PK |
| `event_code` | `varchar(50)` | NOT NULL, UNIQUE |
| `name` | `varchar(200)` | NOT NULL |
| `venue` | `varchar(200)` | NOT NULL |
| `category` | `varchar(100)` | NOT NULL, one of the four categories |
| `start_at` | `timestamptz` | NOT NULL |
| `end_at` | `timestamptz` | NOT NULL, `end_at > start_at` |
| `ticket_price` | `integer` | NOT NULL, `>= 0` |
| `total_seats` | `integer` | NOT NULL, 1–500 |
| `available_seats` | `integer` | NOT NULL, `0 <= available_seats <= total_seats` |
| `version` | `integer` | NOT NULL, default 1, `>= 1` |
| `created_at` / `updated_at` | `timestamptz` | NOT NULL, default `now()` |
| `deleted_at` | `timestamptz` | NULL; soft delete |

Category check:

```sql
CHECK (category IN ('Movies', 'Sports', 'Music Concerts', 'Conference'))
```

Venue/time exclusion (normalized venue, half-open range, active rows only):

```sql
EXCLUDE USING gist (
  LOWER(BTRIM(venue)) WITH =,
  TSTZRANGE(start_at, end_at, '[)') WITH &&
) WHERE (deleted_at IS NULL)
```

### 2.3 `bookings`

| Column | Type | Constraints |
|---|---|---|
| `id` | `uuid` | PK |
| `user_id` | `uuid` | NOT NULL, FK → `users(id)` ON DELETE RESTRICT |
| `event_id` | `uuid` | NOT NULL, FK → `events(id)` ON DELETE RESTRICT |
| `tickets` | `integer` | NOT NULL, `>= 1` |
| `unit_price` | `integer` | NOT NULL, `>= 0`; snapshot |
| `total_price` | `bigint` | NOT NULL, `= unit_price::bigint * tickets` |
| `status` | `varchar(15)` | NOT NULL, default `CONFIRMED`, `CONFIRMED`/`CANCELLED` |
| `booked_at` | `timestamptz` | NOT NULL, default `now()` |
| `cancelled_at` | `timestamptz` | NULL, consistent with status |
| `idempotency_key` | `uuid` | NOT NULL |
| `request_hash` | `varchar(64)` | NOT NULL, SHA-256 hex |

Constraints:
- `UNIQUE (user_id, idempotency_key)`;
- `CHECK (total_price = unit_price::bigint * tickets)`;
- status/`cancelled_at` consistency check;
- FKs `ON DELETE RESTRICT` (booking history preserved).

**`total_price` is computed by FastAPI and inserted.** It is a normal column,
not a generated column. The DB check is a safety net.

---

## 3. Triggers

`event_schedule_guard` (`BEFORE INSERT OR UPDATE`, `FOR EACH ROW`) calls
`validate_event_schedule()`:

- reject `INSERT` when `NEW.start_at <= clock_timestamp()`;
- reject `UPDATE` when `OLD.start_at <= clock_timestamp()`.

Consequences:
- events must be created in the future;
- update, add-seats, and soft-delete all fail once the event has started;
- booking/cancellation inventory writes also fail after start (consistent with
  the business rules).

Service code should pre-check and return `409 EVENT_STARTED`; the trigger is the
final safety net and must be mapped to 409, never 500.

---

## 4. Admin event cancellation

`DELETE /api/events/{id}` runs in one transaction:

1. Lock the event row `FOR UPDATE`; verify it has not started.
2. Select `CONFIRMED` bookings for the event `FOR UPDATE`.
3. Sum their `tickets`; set each to `CANCELLED` with `cancelled_at`.
4. `available_seats += restored_tickets`.
5. Set `deleted_at` and increment `version`.
6. Commit; respond `204`.

Booking rows are preserved. A second delete finds no active event → `404`.
Because only `CONFIRMED` bookings transition, seats cannot be restored twice.

---

## 5. Invariants

1. `0 <= available_seats <= total_seats <= 500`.
2. `ticket_price >= 0`, integer.
3. `event_code` unique.
4. No two active events at the same normalized venue overlap in time.
5. `(user_id, idempotency_key)` unique.
6. `total_price = unit_price * tickets`.
7. Status is `CONFIRMED` or `CANCELLED`; `cancelled_at` agrees with status.
8. Maximum one `ADMIN`.
9. Booking history is never destroyed by cascade.

Application validation is necessary but not sufficient; the database enforces
every invariant above where feasible.

---

## 6. Migration order

1. `CREATE EXTENSION pgcrypto; CREATE EXTENSION btree_gist;`
2. `users` + lower(email) unique + single-admin partial unique.
3. `events` + checks + exclusion + trigger.
4. `bookings` + FKs + checks + unique `(user_id, idempotency_key)`.
5. Listing/search indexes.
6. Seed script (separate from migrations): 1 admin, 10 users, 4 categories,
   7–10 events per category.

Every migration is reversible or explicitly documented as forward-only.

---

## 7. Reference DDL

```sql
CREATE EXTENSION IF NOT EXISTS pgcrypto;
CREATE EXTENSION IF NOT EXISTS btree_gist;

CREATE TABLE users (
    id            uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    name          varchar(100) NOT NULL,
    email         varchar(255) NOT NULL,
    password_hash text NOT NULL,
    role          varchar(10) NOT NULL DEFAULT 'USER'
                  CHECK (role IN ('USER', 'ADMIN')),
    created_at    timestamptz NOT NULL DEFAULT now(),
    updated_at    timestamptz NOT NULL DEFAULT now()
);

CREATE UNIQUE INDEX users_email_lower_uq ON users (lower(email));
CREATE UNIQUE INDEX users_single_admin_uq ON users (role) WHERE role = 'ADMIN';

CREATE TABLE events (
    id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    event_code      varchar(50) NOT NULL UNIQUE,
    name            varchar(200) NOT NULL,
    venue           varchar(200) NOT NULL,
    category        varchar(100) NOT NULL
                    CHECK (category IN ('Movies', 'Sports', 'Music Concerts', 'Conference')),
    start_at        timestamptz NOT NULL,
    end_at          timestamptz NOT NULL,
    ticket_price    integer NOT NULL CHECK (ticket_price >= 0),
    total_seats     integer NOT NULL CHECK (total_seats BETWEEN 1 AND 500),
    available_seats integer NOT NULL
                    CHECK (available_seats >= 0 AND available_seats <= total_seats),
    version         integer NOT NULL DEFAULT 1 CHECK (version >= 1),
    created_at      timestamptz NOT NULL DEFAULT now(),
    updated_at      timestamptz NOT NULL DEFAULT now(),
    deleted_at      timestamptz,
    CHECK (end_at > start_at),
    CONSTRAINT events_no_venue_overlap
      EXCLUDE USING gist (
        LOWER(BTRIM(venue)) WITH =,
        TSTZRANGE(start_at, end_at, '[)') WITH &&
      ) WHERE (deleted_at IS NULL)
);

CREATE INDEX events_start_at_idx ON events (start_at) WHERE deleted_at IS NULL;
CREATE INDEX events_category_idx ON events (category) WHERE deleted_at IS NULL;

CREATE TABLE bookings (
    id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         uuid NOT NULL REFERENCES users (id) ON DELETE RESTRICT,
    event_id        uuid NOT NULL REFERENCES events (id) ON DELETE RESTRICT,
    tickets         integer NOT NULL CHECK (tickets >= 1),
    unit_price      integer NOT NULL CHECK (unit_price >= 0),
    total_price     bigint NOT NULL
                    CHECK (total_price = unit_price::bigint * tickets),
    status          varchar(15) NOT NULL DEFAULT 'CONFIRMED'
                    CHECK (status IN ('CONFIRMED', 'CANCELLED')),
    booked_at       timestamptz NOT NULL DEFAULT now(),
    cancelled_at    timestamptz,
    idempotency_key uuid NOT NULL,
    request_hash    varchar(64) NOT NULL,
    CONSTRAINT bookings_user_idempotency_uq UNIQUE (user_id, idempotency_key),
    CHECK ((status = 'CONFIRMED' AND cancelled_at IS NULL)
        OR (status = 'CANCELLED' AND cancelled_at IS NOT NULL))
);

CREATE INDEX bookings_user_idx ON bookings (user_id, booked_at DESC);
CREATE INDEX bookings_event_idx ON bookings (event_id);
CREATE INDEX bookings_event_status_idx ON bookings (event_id, status);

CREATE OR REPLACE FUNCTION validate_event_schedule()
RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' AND NEW.start_at <= clock_timestamp() THEN
        RAISE EXCEPTION 'Event must start in the future';
    END IF;
    IF TG_OP = 'UPDATE' AND OLD.start_at <= clock_timestamp() THEN
        RAISE EXCEPTION 'Started events cannot be modified';
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER event_schedule_guard
BEFORE INSERT OR UPDATE ON events
FOR EACH ROW EXECUTE FUNCTION validate_event_schedule();
```

---

## 8. Testing

Integration tests use **real PostgreSQL** and cover:
- unique email/event code and single-admin index;
- capacity and inventory checks;
- venue overlap (including concurrent inserts);
- trigger rejections (past insert, started update/delete/add-seats);
- `(user_id, idempotency_key)` uniqueness;
- computed `total_price` consistency check;
- admin event cancellation restoring seats exactly once;
- row-lock behavior and rollback.

---

## 9. Cross-references

- `DDD.md` — authoritative schema
- `RTM.md` §3 — exact approved columns
- [booking-and-concurrency.md](booking-and-concurrency.md)
- [decisions.md](decisions.md)
