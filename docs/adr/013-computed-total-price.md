# ADR-013: Application-computed total price

- Status: Approved
- Decisions: D-30, D-31

## Context
The original schema used `ticket_count` and a PostgreSQL
`GENERATED ALWAYS AS (...) STORED` total. The Product Owner amended the design:
the column is `tickets`, and FastAPI computes the total. A generated column
would also make the insert path less explicit and can complicate some ORM and
migration workflows.

## Decision
- Booking quantity column is `tickets` (API and database).
- `bookings.unit_price` snapshots `events.ticket_price` at booking time.
- FastAPI computes `total_price = unit_price * tickets` and passes it in the
  `INSERT`.
- The database enforces
  `CHECK (total_price = unit_price::BIGINT * tickets)` as a safety net.
- Status values are uppercase `CONFIRMED` / `CANCELLED`.

## Consequences
- Positive: explicit, testable pricing; the DB still rejects inconsistent
  writes; column naming matches the API.
- Negative: application code must compute correctly (covered by unit and
  integration tests).
- Follow-up: tests for price math, snapshotting, and the check constraint.

## Alternatives considered
Database generated column (rejected by Product Owner amendment), computing in a
trigger (hidden logic, harder to test), trusting the client (unsafe).
