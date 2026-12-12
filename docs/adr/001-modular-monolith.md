# ADR-001: Modular monolith

- Status: Approved
- Decision: D-01

## Context
The kata is a bounded application with auth, events, bookings and inventory. It
needs transactional integrity across several tables but has no scaling or team
boundary that justifies distributed components.

## Decision
Build one deployable FastAPI backend with strict internal modules (`auth`,
`events`, `bookings`), one SPA, and one PostgreSQL database.

## Consequences
- Positive: simple transactions, one deploy, easy integration tests.
- Negative: a very large codebase would need extraction later (not our case).
- Follow-up: enforce module boundaries in code review; services own logic.

## Alternatives considered
Microservices (operational overhead, distributed transactions), serverless
functions (cold starts, connection management complexity).
