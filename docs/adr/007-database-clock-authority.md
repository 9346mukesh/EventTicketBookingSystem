# ADR-007: Database clock authority

- Status: Approved
- Decision: D-18

## Context
An event can start while a request waits for a row lock. A Python check before
the wait can be stale by the time the lock is granted.

## Decision
After acquiring the lock, evaluate start/deadline boundaries with PostgreSQL
`clock_timestamp()`. The database is the final time authority.

## Consequences
- Positive: no booking or cancellation after the real start, even under load.
- Negative: time logic lives in SQL; test clock must be controllable.
- Follow-up: boundary tests around `start_at` using DB time.

## Alternatives considered
Application clock before locking (rejected: stale), NTP-synced app clock
(insufficient under lock waits).
