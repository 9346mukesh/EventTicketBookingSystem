# Architecture

**Shape [DECIDED]:** a modular monolith — one deployable backend, one SPA, one
PostgreSQL database, with strict internal module boundaries.

---

## 1. Stack

| Layer | Choice | Status |
|---|---|---|
| Frontend framework | React 19.2 | [DECIDED] |
| Frontend language | JavaScript ES6+ / JSX | [DECIDED] |
| Build tool | Vite | [DECIDED] |
| Styling | Tailwind CSS | [REQUIRED] |
| Routing | React Router | [DECIDED] |
| Backend | Python + FastAPI | [DECIDED] |
| Validation | Pydantic v2 | [DECIDED] |
| ORM | SQLAlchemy 2.x | [DECIDED] |
| Database | PostgreSQL | [DECIDED] |
| DB driver | Psycopg 3 | [DECIDED] |
| Migrations | Alembic | [DECIDED] |
| Backend tests | pytest + HTTPX | [DECIDED] |
| Frontend tests | Vitest + React Testing Library | [DECIDED] |
| Browser tests | Playwright | [DECIDED] |
| Backend lint | Ruff | [DECIDED] |
| Frontend lint | ESLint | [DECIDED] |
| Python deps | uv | [DECIDED] |

---

## 2. Why a modular monolith [DECIDED]

The kata is a bounded application, not a distributed platform. A monolith gives
us clear separation of concerns, simple transactions, easy deployment, and
straightforward integration tests. Microservices, CQRS, Redis, Celery, GraphQL
and WebSockets are explicitly **non-goals** for this scope.

---

## 3. Backend module layout [DECIDED]

```
backend/
  app/
    __init__.py
    main.py              # app factory, router mounting, error handlers

    routers/
      __init__.py
      auth.py
      events.py
      bookings.py

    services/
      __init__.py
      auth_service.py
      event_service.py
      booking_service.py

    repositories/
      __init__.py
      user_repository.py
      event_repository.py
      booking_repository.py

    schemas/
      __init__.py
      auth.py
      event.py
      booking.py

    models/
      __init__.py
      user.py
      event.py
      booking.py

    core/
      __init__.py
      settings.py        # settings from environment
      database.py        # engine, session factory, dependency
      security.py        # password hashing, JWT encode/decode
  alembic/
  alembic.ini
  tests/
    conftest.py          # HTTPX / TestClient fixtures
    unit/                # pure business rules
    api/                 # HTTPX against the app
    integration/         # real PostgreSQL: constraints, locks, transactions
    e2e/                 # end-to-end placeholders / Playwright later
  requirements.txt       # pinned dependencies (installed with uv)
  pytest.ini
```

**Rules [DECIDED]:** services own business logic; routers stay thin (parse,
authorize, delegate, map result); SQL lives in repositories, not in routers;
cross-cutting concerns (auth principal, DB session) arrive as dependencies.

**Package management [DECIDED]:** dependencies are declared in
`requirements.txt` and installed with `uv` into a project virtual environment
(`uv venv && uv pip install -r requirements.txt`). pytest is configured in
`pytest.ini`; Ruff runs with its defaults in this phase.

---

## 4. Frontend module layout [DECIDED]

```
frontend/
  public/
  src/
    components/
      common/
      events/
      bookings/
      layout/
    pages/
      Login.jsx
      Register.jsx
      Dashboard.jsx
      EventDetails.jsx
      MyBookings.jsx
      AdminDashboard.jsx
    services/
      api.js
      authService.js
      eventService.js
      bookingService.js
    hooks/
    routes/
    context/
    utils/
    App.jsx
    main.jsx
  package.json
```

Tests live beside the code they exercise as `*.test.jsx` (Vitest + RTL), with
Playwright journeys in a top-level `e2e/` folder added in Part 8.

---

## 5. Request topology and deployment [DECIDED]

- Frontend on **Vercel**.
- Backend on **Render**.
- Database on **Neon PostgreSQL**.
- Browser calls **same-origin `/api/*`**; Vercel rewrites/proxies to Render.
- Secrets only in environment variables, never committed.

```
Browser ──https──> Vercel (SPA + /api/* rewrite) ──https──> Render (FastAPI) ──> Neon Postgres
```

Same-origin is deliberate: it keeps HttpOnly cookies first-party and lets us
enforce a strict Origin allowlist for CSRF (see [auth-security.md](auth-security.md)).
CORS is configured only for local development, where the Vite dev server and the
FastAPI server run on different ports.

The seed script (`python -m app.cli.seed`) is run out-of-band in development and
demo environments only; it is never part of a migration or the production boot
path.

---

## 6. Configuration [IMPL]

All via environment variables, with a documented `.env.example`:

- `DATABASE_URL` (Postgres, psycopg3 driver)
- `JWT_SECRET` / signing keys
- `ACCESS_TOKEN_TTL` (default 15m)
- `REFRESH_TOKEN_TTL` (default 7d)
- `ALLOWED_ORIGINS`
- `ENV` (dev/test/prod)

No secret defaults in code for production. Tests use a dedicated test database.

---

## 7. Non-goals

Explicitly out of scope: microservices, message queues, caching layers, real
payments, email delivery, WebSockets, GraphQL, multi-tenancy, and any random
payment-failure simulation.

---

## 8. Cross-references

- Data model: [database.md](database.md)
- Endpoints: [api-contract.md](api-contract.md)
- Concurrency: [booking-and-concurrency.md](booking-and-concurrency.md)
- Security: [auth-security.md](auth-security.md)
