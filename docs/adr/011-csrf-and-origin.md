# ADR-011: CSRF, origins and deployment topology

- Status: Approved
- Decisions: D-25, D-27, D-29

## Context
Only cookie-authenticated requests are CSRF-vulnerable. Bearer requests are not,
because a cross-site form cannot set an `Authorization` header. The deployment
also determines whether the refresh cookie is first-party.

## Decision
- CSRF protection applies **only** to cookie-authenticated state-changing
  endpoints: `POST /api/auth/refresh` and `POST /api/auth/logout`.
- Mechanism: `GET /api/auth/csrf` issues a token and sets a readable
  `csrf_token` cookie; the client echoes it in `X-CSRF-Token`. The server checks
  header/cookie match and an Origin allowlist.
- Event reads are public; all event writes require an ADMIN Bearer token.
- Deployment: Vercel (SPA) proxies `/api/*` to Render (FastAPI), with Neon
  PostgreSQL. Cookies stay first-party; CORS is needed only for local
  development.
- Production refresh cookie: `HttpOnly`, `Path=/api/auth`, `SameSite=Lax`,
  `Secure`.

## Consequences
- Positive: minimal CSRF surface; no third-party cookie issues; simple CORS.
- Negative: the Vercel rewrite must be configured correctly in every environment.
- Follow-up: tests for missing/invalid CSRF and disallowed Origin.

## Alternatives considered
CSRF on all mutations (unnecessary for Bearer calls), cross-origin API with
third-party cookies (blocked by modern browsers), permissive CORS (weakens the
origin boundary).
