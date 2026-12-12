# Database Design Document (DDD)
## Event Ticket Booking System

| Document Information | Details |
|---|---|
| Project Name | Event Ticket Booking System |
| Document | Database Design Document |
| Version | 1.0 |
| Database | PostgreSQL |
| ORM | SQLAlchemy |
| Migration Tool | Alembic |
| Schema Status | Finalized |

---

## 1. Introduction

### 1.1 Purpose

This document describes the database design of the Event Ticket Booking System.

It defines:

- Database architecture.
- Entity Relationship Diagram.
- Table structures.
- Primary and foreign keys.
- Database indexes.
- Constraints.
- Triggers and functions.
- Data integrity rules.
- Transaction and concurrency considerations.

### 1.2 Database Technology

PostgreSQL is used as the relational database management system.

Required extensions:

| Extension | Purpose |
|---|---|
| pgcrypto | UUID generation using gen_random_uuid() |
| btree_gist | GiST support for scalar equality comparisons in exclusion constraints |

---

## 2. Entity Relationship Diagram (ERD)

### 2.1 ERD Overview

The database consists of three primary entities:

1. USERS
2. EVENTS
3. BOOKINGS

The relationships are:

- One user can have multiple bookings.
- One event can have multiple bookings.
- Each booking belongs to one user and one event.

### 2.2 ERD Diagram

```mermaid
erDiagram
    USERS ||--o{ BOOKINGS : creates
    EVENTS ||--o{ BOOKINGS : receives

    USERS {
        UUID id PK
        VARCHAR name
        VARCHAR email UK
        TEXT password_hash
        VARCHAR role
        TIMESTAMPTZ created_at
        TIMESTAMPTZ updated_at
    }

    EVENTS {
        UUID id PK
        VARCHAR event_code UK
        VARCHAR name
        VARCHAR venue
        VARCHAR category
        TIMESTAMPTZ start_at
        TIMESTAMPTZ end_at
        INTEGER ticket_price
        INTEGER total_seats
        INTEGER available_seats
        INTEGER version
        TIMESTAMPTZ created_at
        TIMESTAMPTZ updated_at
        TIMESTAMPTZ deleted_at
    }

    BOOKINGS {
        UUID id PK
        UUID user_id FK
        UUID event_id FK
        INTEGER tickets
        INTEGER unit_price
        BIGINT total_price
        VARCHAR status
        TIMESTAMPTZ booked_at
        TIMESTAMPTZ cancelled_at
        UUID idempotency_key
        VARCHAR request_hash
    }
```

---

## 3. Table Design

### 3.1 USERS Table

**Purpose:** Stores user account information and authentication details.

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK, Default gen_random_uuid() | Unique user identifier |
| name | VARCHAR(100) | NOT NULL | User name |
| email | VARCHAR(255) | NOT NULL | Email address |
| password_hash | TEXT | NOT NULL | Hashed password |
| role | VARCHAR(10) | NOT NULL, DEFAULT USER, CHECK | USER or ADMIN |
| created_at | TIMESTAMPTZ | NOT NULL, DEFAULT NOW() | Creation timestamp |
| updated_at | TIMESTAMPTZ | NOT NULL, DEFAULT NOW() | Last update timestamp |

**Business Rules:**

- Email addresses must be unique regardless of letter case.
- The role must be either USER or ADMIN.
- The database allows at most one ADMIN account.
- Passwords must be stored as hashes.

### 3.2 EVENTS Table

**Purpose:** Stores event information, schedules, pricing and seat availability.

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK, Default gen_random_uuid() | Unique event identifier |
| event_code | VARCHAR(50) | NOT NULL, UNIQUE | Unique event code |
| name | VARCHAR(200) | NOT NULL | Event name |
| venue | VARCHAR(200) | NOT NULL | Event venue |
| category | VARCHAR(100) | NOT NULL | Event category: `Movies`, `Sports`, `Music Concerts`, `Conference` |
| start_at | TIMESTAMPTZ | NOT NULL | Event start time |
| end_at | TIMESTAMPTZ | NOT NULL | Event end time |
| ticket_price | INTEGER | NOT NULL, CHECK >= 0 | Ticket price |
| total_seats | INTEGER | NOT NULL, CHECK 1–500 | Total seat capacity |
| available_seats | INTEGER | NOT NULL, CHECK | Available seats |
| version | INTEGER | NOT NULL, DEFAULT 1 | Optimistic concurrency version |
| created_at | TIMESTAMPTZ | NOT NULL, DEFAULT NOW() | Creation timestamp |
| updated_at | TIMESTAMPTZ | NOT NULL, DEFAULT NOW() | Last update timestamp |
| deleted_at | TIMESTAMPTZ | NULL | Soft deletion timestamp |

**Business Rules:**

- Event codes must be unique.
- Event end time must be later than event start time.
- Ticket price cannot be negative.
- Total seats must be between 1 and 500.
- Available seats cannot be negative.
- Available seats cannot exceed total seats.
- Active events cannot overlap at the same normalized venue.
- Events must start in the future when inserted.
- Started events cannot be modified.
- Soft-deleted events are excluded from active venue scheduling constraints.

### 3.3 BOOKINGS Table

**Purpose:** Stores ticket booking transactions and cancellation details.

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK, Default gen_random_uuid() | Unique booking identifier |
| user_id | UUID | FK, NOT NULL | User reference |
| event_id | UUID | FK, NOT NULL | Event reference |
| tickets | INTEGER | NOT NULL, CHECK >= 1 | Number of tickets |
| unit_price | INTEGER | NOT NULL, CHECK >= 0 | Price per ticket at booking time |
| total_price | BIGINT | NOT NULL, CHECK = unit_price × tickets | Total booking price, computed by FastAPI |
| status | VARCHAR(15) | NOT NULL, DEFAULT CONFIRMED, CHECK | Booking status |
| booked_at | TIMESTAMPTZ | NOT NULL, DEFAULT NOW() | Booking timestamp |
| cancelled_at | TIMESTAMPTZ | NULL | Cancellation timestamp |
| idempotency_key | UUID | NOT NULL | Client-generated retry key |
| request_hash | VARCHAR(64) | NOT NULL | SHA-256 request fingerprint |

**Foreign Key Relationships:**

- user_id references users(id) ON DELETE RESTRICT.
- event_id references events(id) ON DELETE RESTRICT.

**Computed by the application:**

FastAPI calculates `total_price = unit_price::BIGINT * tickets` and passes it in
the `INSERT`. The database enforces consistency with:

```sql
CHECK (total_price = unit_price::BIGINT * tickets)
```

No generated column is used.

**Business Rules:**

- Ticket count must be at least one.
- Unit price is captured at booking time.
- Total price is computed by FastAPI and inserted; the database checks consistency.
- Booking status must be CONFIRMED or CANCELLED.
- Confirmed bookings must have cancelled_at as NULL.
- Cancelled bookings must have a cancellation timestamp.
- A user cannot reuse an idempotency key for a different booking request.

---

## 4. Database Relationships

| Parent Table | Child Table | Relationship | Foreign Key |
|---|---|---|---|
| users | bookings | One-to-Many | bookings.user_id |
| events | bookings | One-to-Many | bookings.event_id |

### Referential Integrity

Both booking foreign keys use ON DELETE RESTRICT.

This prevents deletion of users or events that are referenced by booking records.

Events are soft-deleted to preserve historical booking information.

---

## 5. Indexing Strategy

Indexes are created to improve query performance and enforce uniqueness.

### 5.1 Users Indexes

**Index 1: Case-insensitive email uniqueness**

```sql
CREATE UNIQUE INDEX users_email_unique
ON users (LOWER(email));
```

Purpose:
- Prevent duplicate email addresses.
- Support case-insensitive email lookup.

**Index 2: Single ADMIN restriction**

```sql
CREATE UNIQUE INDEX users_single_admin
ON users (role)
WHERE role = 'ADMIN';
```

Purpose:
- Enforce a maximum of one ADMIN account.

### 5.2 Events Indexes

**Index 3: Event start time**

```sql
CREATE INDEX events_start_at_idx
ON events (start_at)
WHERE deleted_at IS NULL;
```

Purpose:
- Improve upcoming event queries.

**Index 4: Event category**

```sql
CREATE INDEX events_category_idx
ON events (category)
WHERE deleted_at IS NULL;
```

Purpose:
- Improve event category filtering.

**Index 5: Venue scheduling exclusion constraint**

```sql
ALTER TABLE events
ADD CONSTRAINT events_no_venue_overlap
EXCLUDE USING GIST (
    LOWER(BTRIM(venue)) WITH =,
    TSTZRANGE(start_at, end_at, '[)') WITH &&
)
WHERE (deleted_at IS NULL);
```

Purpose:
- Prevent overlapping active event schedules at the same normalized venue.
- Normalize venue comparison using LOWER and BTRIM.
- Use half-open time ranges so one event can start exactly when another ends.

### 5.3 Bookings Indexes

**Index 6: User booking history**

```sql
CREATE INDEX bookings_user_idx
ON bookings (user_id, booked_at DESC);
```

Purpose:
- Improve retrieval of user booking history.
- Support chronological booking listing.

**Index 7: Event bookings**

```sql
CREATE INDEX bookings_event_idx
ON bookings (event_id);
```

Purpose:
- Improve event-related booking lookups.

**Index 8: Event and booking status**

```sql
CREATE INDEX bookings_event_status_idx
ON bookings (event_id, status);
```

Purpose:
- Improve event booking queries filtered by status.

**Additional Unique Constraint: Booking idempotency**

```sql
CONSTRAINT booking_idempotency_unique
UNIQUE (user_id, idempotency_key)
```

Purpose:
- Prevent duplicate booking records for the same user and idempotency key.

---

## 6. Database Triggers and Functions

### 6.1 Event Schedule Validation Trigger

**Trigger Name:** event_schedule_guard

**Function Name:** validate_event_schedule()

**Trigger Event:**
- BEFORE INSERT
- BEFORE UPDATE

**Execution Level:** FOR EACH ROW

**Function Implementation:**

```sql
CREATE OR REPLACE FUNCTION validate_event_schedule()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.start_at <= clock_timestamp() THEN
        RAISE EXCEPTION 'Event must start in the future';
    END IF;

    IF TG_OP = 'UPDATE'
       AND OLD.start_at <= clock_timestamp() THEN
        RAISE EXCEPTION 'Started events cannot be modified';
    END IF;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

**Trigger Definition:**

```sql
CREATE TRIGGER event_schedule_guard
BEFORE INSERT OR UPDATE ON events
FOR EACH ROW
EXECUTE FUNCTION validate_event_schedule();
```

**Responsibilities:**

1. Prevent creation of events whose start time has passed.
2. Prevent modification of events that have already started.
3. Execute validation before database changes are applied.

### 6.2 Trigger Execution Flow

```mermaid
flowchart TD
    A[INSERT or UPDATE Event]
    B[Trigger Executes]
    C{New Start Time in Future?}
    D[Reject Operation]
    E{Is UPDATE?}
    F{Old Event Already Started?}
    G[Reject Operation]
    H[Allow Database Operation]

    A --> B
    B --> C
    C -->|No| D
    C -->|Yes| E
    E -->|No| H
    E -->|Yes| F
    F -->|Yes| G
    F -->|No| H
```

---

## 7. Database Constraints

### 7.1 Primary Key Constraints

All three tables use UUID primary keys.

### 7.2 Unique Constraints

- Event code uniqueness.
- Case-insensitive user email uniqueness.
- Single ADMIN restriction.
- User and idempotency key uniqueness.

### 7.3 Check Constraints

| Table | Constraint | Validation |
|---|---|---|
| users | role | USER or ADMIN |
| events | ticket_price | Greater than or equal to zero |
| events | total_seats | Between 1 and 500 |
| events | available_seats | Between zero and total_seats |
| events | category | One of the four fixed categories |
| events | event_valid_time | end_at > start_at |
| events | version | Greater than or equal to one |
| bookings | tickets | At least one |
| bookings | unit_price | Greater than or equal to zero |
| bookings | total_price | Equals unit_price × tickets |
| bookings | status | CONFIRMED or CANCELLED |
| bookings | booking_cancellation_consistency | Status and cancellation timestamp must agree |

### 7.4 Exclusion Constraint

The events_no_venue_overlap constraint prevents simultaneous active events at the same normalized venue.

### 7.5 Foreign Key Constraints

Booking references to users and events use ON DELETE RESTRICT.

---

## 8. Soft Deletion Strategy

Events are not permanently deleted during normal application operations.

The deleted_at column identifies soft-deleted events.

- NULL means the event is active.
- A timestamp means the event has been soft-deleted.

Soft deletion preserves booking history and allows the venue/time slot to be reused.

When an event is soft-deleted, all of its `CONFIRMED` bookings are set to
`CANCELLED`, `cancelled_at` is populated, and their `tickets` are restored to
`available_seats`. The booking rows are never deleted.

Application event listing and search queries must exclude soft-deleted events.

---

## 9. Booking Price Management

The booking table stores unit_price at the time of booking.

This ensures historical booking amounts remain unchanged if the event ticket price is updated later.

The total_price column is computed by FastAPI and passed in the INSERT:

```text
total_price = unit_price × tickets
```

The database enforces `CHECK (total_price = unit_price::BIGINT * tickets)`.
No generated column is used.

---

## 10. Idempotency Strategy

Booking requests use two fields:

- idempotency_key
- request_hash

The idempotency key is generated by the client.

The database enforces uniqueness for the combination:

```text
(user_id, idempotency_key)
```

The request hash represents a canonical SHA-256 fingerprint of the booking request.

Expected application behavior:

1. Receive the idempotency key.
2. Calculate the canonical request hash.
3. Check whether the key has already been used by the user.
4. If the existing hash matches, return the original booking result.
5. If the hash differs, reject the conflicting retry.
6. If the key is new, process the booking transaction.

---

## 11. Concurrency Management

### 11.1 Booking Concurrency

PostgreSQL transactions must ensure that simultaneous booking requests cannot oversell an event.

The booking operation must:

- Check event availability.
- Atomically reserve the requested seats.
- Create the booking record.
- Commit the transaction only if all operations succeed.
- Roll back changes if booking creation fails.

### 11.2 Cancellation Concurrency

Cancellation must ensure that:

- Only the booking owner can cancel.
- Cancellation happens before the event starts.
- A confirmed booking can be cancelled only once.
- Seats are restored exactly once.
- Booking status and seat availability are updated atomically.

### 11.3 Optimistic Concurrency

The events table contains a version column.

It supports detecting concurrent administrative updates.

An update should compare the expected version with the current database version.

A successful update increments the version.

An update using an outdated version must be rejected as a concurrency conflict.

---

## 12. Database Migration Strategy

Alembic will manage database schema migrations.

Migration responsibilities include:

- Creating database tables.
- Adding constraints and indexes.
- Installing required PostgreSQL extensions.
- Creating trigger functions and triggers.
- Modifying schema objects when requirements change.

The migration scripts must preserve the finalized database design.

A separate, idempotent seed script (not a migration) creates 1 ADMIN, 10 USERs,
the four categories and 7–10 future events per category. It reads credentials
from `SEED_ADMIN_EMAIL`, `SEED_ADMIN_PASSWORD` and `SEED_USER_PASSWORD`.

---

## 13. Database Testing Requirements

The following database-level scenarios must be covered by automated integration tests.

| Test ID | Test Scenario |
|---|---|
| DB_001 | Case-insensitive duplicate email rejected |
| DB_002 | Multiple ADMIN accounts rejected |
| DB_003 | Duplicate event code rejected |
| DB_004 | Overlapping venue schedules rejected |
| DB_005 | Non-overlapping venue schedules accepted |
| DB_006 | Generated booking total calculated correctly |
| DB_007 | Duplicate user/idempotency key rejected |
| DB_008 | Event soft deletion preserves booking records |
| DB_009 | Started event modification rejected |
| DB_010 | Past event creation rejected |
| DB_011 | Invalid seat availability rejected |
| DB_012 | Concurrent event updates detected using version |
| DB_013 | Admin event deletion cancels all confirmed bookings |
| DB_014 | Admin event deletion restores seats exactly once |
| DB_015 | Inconsistent total_price is rejected by check constraint |
| DB_016 | Trigger rejects update/delete after event start |

These tests supplement the API-level test cases documented in the TCD.

---

## 14. Final Database Summary

| Component | Count / Design |
|---|---|
| Database | PostgreSQL |
| Tables | 3 |
| Primary Keys | 3 UUID primary keys |
| Foreign Key Relationships | 2 |
| Index Definitions | 8 |
| Additional Unique Constraint | 1 |
| Check Constraints | Multiple |
| Exclusion Constraints | 1 |
| Trigger Functions | 1 |
| Triggers | 1 |
| Generated Columns | 0 (total_price is app-computed) |
| Soft Delete | Supported |
| Idempotency | Supported |
| Optimistic Concurrency | Supported |
| Seed Script | Supported |

---

## 15. Conclusion

The finalized database design provides a strong foundation for the Event Ticket Booking System.

PostgreSQL constraints enforce data integrity, indexes support common queries, triggers protect event scheduling rules, and transaction-based operations protect ticket availability.

The database design will serve as the source of truth for SQLAlchemy models, Alembic migrations, service-layer implementation and automated integration tests.