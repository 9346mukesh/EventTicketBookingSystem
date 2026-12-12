# ADR-004: Deterministic booking

- Status: Approved
- Decisions: D-09, D-10

## Context
Early proposals included random payment failures and a prime-number test. Neither
comes from the assignment, and both make behaviour unpredictable and tests flaky.

## Decision
A booking is confirmed **iff** authentication, authorization, validation, event
eligibility, inventory checks and the database transaction all pass. No payment
simulation, no random failure rate.

## Consequences
- Positive: predictable, explainable, testable.
- Negative: none for this scope.
- Follow-up: tests assert both success and each rejection reason.

## Alternatives considered
Random failure simulation (rejected: non-deterministic, not required), external
payment sandbox (rejected: out of scope).
