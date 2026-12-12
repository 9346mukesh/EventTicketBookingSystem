# ADR-012: Admin event cancellation

- Status: Approved
- Decision: D-34

## Context
The original design allowed a soft-delete but left the fate of existing bookings
undefined. Deleting an event that customers have paid for would strand confirmed
bookings and corrupt inventory reconciliation.

## Decision
`DELETE /api/events/{id}` is an ADMIN action that, in one transaction:

1. locks the event row `FOR UPDATE` and rejects the request if the event has
   started (`409 EVENT_STARTED`);
2. locks the event's `CONFIRMED` bookings;
3. transitions each to `CANCELLED` with `cancelled_at`;
4. restores the sum of their `tickets` to `available_seats`;
5. sets `deleted_at` and increments `version`;
6. returns `204 No Content`.

Booking rows are preserved (no cascade delete). A second delete returns `404`.
Only `CONFIRMED` rows transition, so seats are restored exactly once even under
concurrent user cancellation (event-first lock order, ADR-006).

## Consequences
- Positive: consistent inventory, preserved history, clear customer-visible
  state (`CANCELLED` in My Bookings).
- Negative: the operation takes locks over all confirmed bookings of the event;
  acceptable at the assignment's scale.
- Follow-up: integration tests for cascade, exact-once restoration, and the
  double-delete case.

## Alternatives considered
Hard delete (destroys history, violates FK integrity), leave bookings
`CONFIRMED` (inconsistent state), forbid deleting events with bookings (too
restrictive for an admin).
