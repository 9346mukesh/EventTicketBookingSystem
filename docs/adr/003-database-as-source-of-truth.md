# ADR-003: Database as source of truth

- Status: Approved
- Decisions: D-06, D-07, D-08; see also ADR-008

## Context
Application checks alone can pass concurrently and still persist invalid state.

## Decision
PostgreSQL enforces every invariant it can:
- unique `event_code`; case-insensitive unique email;
- `0 <= available_seats <= total_seats <= 500`;
- integer, non-negative `ticket_price`;
- `(user_id, idempotency_key)` unique;
- `total_price = unit_price::BIGINT * tickets` (application-computed, DB-checked);
- venue/time exclusion (ADR-008).

## Consequences
- Positive: invalid state is impossible regardless of request ordering.
- Negative: migrations and tests must run on real PostgreSQL.
- Follow-up: integration tests never use SQLite.

## Alternatives considered
Application-only validation (rejected: race-prone), triggers for everything
(rejected: hidden logic, harder debugging).
