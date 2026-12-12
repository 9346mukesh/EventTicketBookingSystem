# Authentication & Security

Approved design: **access JWT in frontend memory + `Authorization: Bearer`**, and
**refresh JWT in an HttpOnly cookie**. This follows `RTM.md` §2, REQ-03 and
REQ-21.

---

## 1. Tokens

| Token | Lifetime | Storage | Transport |
|---|---|---|---|
| Access JWT | 15 minutes | Frontend memory only | `Authorization: Bearer <token>` |
| Refresh JWT | 7 days | HttpOnly cookie | Sent automatically to `/api/auth/*` |

Rules:
- Login returns the access token in the response body.
- Refresh token is never readable by JavaScript.
- No access or refresh token in `localStorage` / `sessionStorage`.
- No refresh rotation, no server-side session table, no `token_version`, no
  `is_active` in Part 0. The approved schema has none of these.
- Logout clears the refresh cookie; the client drops the in-memory access token.
  Because tokens are stateless, an already-issued access token remains valid
  until its 15-minute expiry; this is accepted for the assignment scope.

JWT validation checks signature, expiry, issuer and audience.

---

## 2. Cookie attributes

- Name: `refresh_token`.
- `HttpOnly`, `Path=/api/auth`, `SameSite=Lax`, `Secure` in production.
- Never set with a `Domain` broader than the deployment.
- Same-origin `/api/*` rewrite keeps the cookie first-party.

---

## 3. CSRF

CSRF applies **only** to cookie-authenticated state-changing endpoints:

- `POST /api/auth/refresh`
- `POST /api/auth/logout`

All other mutations use the Bearer access token and are not CSRF-vulnerable.

Mechanism:
- `GET /api/auth/csrf` issues a token and sets a readable `csrf_token` cookie.
- The client sends the token in `X-CSRF-Token`.
- The server verifies header/cookie match and enforces an Origin allowlist.
- Failure → `403 CSRF_FAILED`.

The frontend calls `GET /api/auth/csrf` after a reload before attempting refresh.

---

## 4. Passwords

- **Argon2id** hashing (`pwdlib[argon2]` recommended).
- Minimum 8 characters, maximum 128; no forced composition rules.
- Login throttle: 5 failures per (email + IP) per 15 minutes → `429` with
  `Retry-After`; uniform `401` message for bad credentials.
- No account lockout (avoids denial-of-service against a known email).
- Password hashes are never returned or logged.

---

## 5. Authorization matrix

| Capability | USER | ADMIN |
|---|---|---|
| Register / login / refresh / logout / me | ✅ | ✅ |
| Browse/search events, categories | ✅ | ✅ |
| Book tickets | ✅ | ❌ |
| My Bookings | ✅ | ❌ |
| Cancel own booking | ✅ | ❌ |
| Create/update event | ❌ | ✅ |
| Delete/cancel event (cascades bookings) | ❌ | ✅ |
| Add seats | ❌ | ✅ |
| Cancel another user's individual booking | ❌ | ❌ |

Role is loaded from the database on each request; token claims alone are not
trusted for authorization.

---

## 6. Protected-request pipeline

1. Read `Authorization: Bearer`; verify signature, expiry, issuer, audience.
2. Load the user by id; reject if missing.
3. Load the current role from the database.
4. Enforce the role for the route.
5. For `refresh`/`logout`, verify CSRF token and Origin.
6. Delegate to the service.

Failures map to `401 UNAUTHENTICATED`, `403 FORBIDDEN`, `403 CSRF_FAILED`.

---

## 7. Threats considered

| Threat | Mitigation |
|---|---|
| XSS reading tokens | Access token only in memory; refresh in HttpOnly cookie. |
| CSRF on refresh/logout | CSRF token + Origin allowlist + SameSite. |
| Refresh token exposure | HttpOnly, scoped path, Secure in production. |
| Privilege escalation | DB-sourced role; admin routes guarded. |
| Enumeration | uniform login failure messages. |
| Secret leakage | env vars only; no secrets in Git or errors. |
| Stale admin write | optimistic `version`. |

Accepted residual risk: an access token stolen from memory (XSS) is valid for up
to 15 minutes, and logout does not revoke it server-side.

---

## 8. Out of scope

Email verification, password reset, MFA, OAuth, SSO, refresh rotation, server-side
session revocation.

---

## 9. Cross-references

- Endpoints: [api-contract.md](api-contract.md) §3
- Decisions: [decisions.md](decisions.md) D-21…D-26
- RTM: [RTM.md](RTM.md) REQ-03, REQ-21
