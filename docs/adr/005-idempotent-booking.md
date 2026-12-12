# ADR-005: Idempotent booking

- Status: Approved
- Decisions: D-11, D-12, D-13, D-14, D-15

## Context
After a timeout the client cannot know whether a booking committed. Blind retry
can double-book and double-decrement inventory.

## Decision
- Require a client-generated UUID `Idempotency-Key` per booking.
- Compute a SHA-256 fingerprint over `(user_id, event_id, tickets)`.
- Enforce `UNIQUE (user_id, idempotency_key)` on `bookings`.
- Same key + same hash → replay the original result (`200`).
- Same key + different hash → `409 IDEMPOTENCY_CONFLICT`.
- Failed transaction rolls back the claim; later retries are re-evaluated.
- Store the key/hash on the booking; no TTL (see O-04).

## Consequences
- Positive: safe retries; no duplicate seats; simple storage.
- Negative: clients must reuse keys correctly; documented in the UI/client.
- Follow-up: concurrency tests for duplicate keys.

## Alternatives considered
Separate idempotency table (unnecessary here), server-generated keys (cannot
protect a client retry).
