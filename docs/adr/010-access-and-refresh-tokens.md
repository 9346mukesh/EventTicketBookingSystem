# ADR-010: Access and refresh token authentication

- Status: Approved
- Decisions: D-21, D-22, D-23, D-24; related ADR-011

## Context
The SPA needs authenticated API calls without exposing long-lived credentials to
JavaScript. An earlier draft stored both tokens in HttpOnly cookies; the Product
Owner selected the approved RTM design instead.

## Decision
- **Access token:** JWT kept only in frontend memory, sent as
  `Authorization: Bearer <token>`, lifetime 15 minutes.
- **Refresh token:** JWT in an HttpOnly cookie scoped to `/api/auth`,
  `SameSite=Lax`, `Secure` in production, lifetime 7 days.
- Login returns the access token in the response body and sets the refresh cookie.
  `POST /api/auth/refresh` returns a new access token.
- Logout clears the refresh cookie; the client drops its in-memory access token.
- **No** refresh rotation, **no** server-side session table, **no**
  `token_version`, **no** `is_active`.
- Role is loaded from the database on each protected request, never trusted from
  client input or unverified claims.

## Consequences
- Positive: refresh token is unreadable by JavaScript; access token is
  short-lived and never persisted; deployment stays stateless.
- Negative: an already-issued access token remains valid until expiry after
  logout (accepted for the assignment scope); a stolen access token is usable for
  up to 15 minutes.
- Follow-up: tests for cookie attributes, Bearer enforcement, refresh, logout.

## Alternatives considered
Both tokens in cookies with server sessions (more moving parts, contradicts the
approved stateless decision), both tokens in memory/localStorage (refresh token
exposed to XSS).
