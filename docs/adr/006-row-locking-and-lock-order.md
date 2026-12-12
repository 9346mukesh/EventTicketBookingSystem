# ADR-006: Row locking and lock order

- Status: Approved
- Decisions: D-16, D-17

## Context
Two requests can read the same available-seat count before either writes,
causing oversell. Concurrent operations on different tables can also deadlock.

## Decision
- Booking, add-seats and cancellation take `SELECT ... FOR UPDATE` on the
  **event** row first.
- Cancellation then locks the booking row.
- One consistent order everywhere: event → booking.
- Multi-step changes run in a single transaction.

## Consequences
- Positive: serialized inventory changes; no oversell; low deadlock risk.
- Negative: a hot event serializes bookings (acceptable at this scale).
- Follow-up: deadlock handling with a bounded retry.

## Alternatives considered
Optimistic inventory counters (more retries, harder reasoning), advisory locks
(less precise), serializable isolation alone (still needs retries).
