# ADR-002: Technology stack

- Status: Approved
- Decisions: D-02, D-03, D-04, D-05

## Context
The assignment allows Node, Python or Ruby, and requires a real database and a
React + Tailwind SPA.

## Decision
- Backend: Python + FastAPI + Pydantic v2 + SQLAlchemy 2.x.
- Database: PostgreSQL with Psycopg 3; Alembic migrations.
- Frontend: React 19.2 + Vite + Tailwind + React Router.
- Tests: pytest + HTTPX, Vitest + RTL, Playwright.
- Tooling: uv, Ruff, ESLint.

## Consequences
- Positive: strong typing at the boundary, mature async support, first-class
  Postgres features (locks, exclusion constraints, `clock_timestamp`), fast UI
  iteration with Vite.
- Negative: two ecosystems to keep configured.
- Follow-up: pin versions; document setup in README.

## Alternatives considered
Node/NestJS (viable, no strong reason to prefer), SQLite (fails concurrency
requirements), MongoDB (weaker relational invariants for inventory).
