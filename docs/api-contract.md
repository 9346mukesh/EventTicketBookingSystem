# API Contract

Approved contract for the Event Ticket Booking System. Where this file and
`RTM.md` disagree, `RTM.md` wins; this file is the implementation-facing detail.

---

## 1. Conventions

- Base path: `/api`.
- JSON request/response, including errors.
- **Auth:** access JWT in `Authorization: Bearer <token>`, stored only in
  frontend memory. Refresh JWT is an HttpOnly cookie.
- **CSRF:** required only for cookie-authenticated state-changing endpoints:
  `POST /api/auth/refresh` and `POST /api/auth/logout`. Send `X-CSRF-Token`.
- **Idempotency:** `POST /api/events/{id}/book` requires `Idempotency-Key: <uuid>`.
- Timestamps: ISO-8601 UTC. IDs: UUID strings.
- Prices: integer whole currency units.

---

## 2. Error envelope

```json
{
  "error": {
    "code": "INSUFFICIENT_SEATS",
    "message": "Not enough seats are available.",
    "details": { "requested": 5, "available": 2 }
  }
}
```

Never expose stack traces, SQL, credentials, or hashes.

### Error catalogue

| Code | HTTP | Meaning |
|---|---|---|
| `VALIDATION_ERROR` | 422 | Invalid body/params/query. |
| `UNAUTHENTICATED` | 401 | Missing/invalid/expired access token. |
| `FORBIDDEN` | 403 | Wrong role. |
| `CSRF_FAILED` | 403 | Missing/invalid CSRF token or origin. |
| `NOT_FOUND` | 404 | Unknown route/resource (also non-owner booking access). |
| `METHOD_NOT_ALLOWED` | 405 | Unsupported method. |
| `EMAIL_EXISTS` | 409 | Duplicate email on registration. |
| `EVENT_CODE_EXISTS` | 409 | Duplicate event code. |
| `VENUE_OVERLAP` | 409 | Overlapping active event at same venue. |
| `IDEMPOTENCY_CONFLICT` | 409 | Same key, different request. |
| `INSUFFICIENT_SEATS` | 409 | Requested tickets exceed availability. |
| `EVENT_STARTED` | 409 | Event already started (book/update/delete/add-seats/cancel). |
| `BOOKING_ALREADY_CANCELLED` | 409 | Duplicate cancellation. |
| `CAPACITY_EXCEEDED` | 409 | Add-seats would exceed 500. |
| `STALE_EVENT_VERSION` | 409 | Optimistic-lock mismatch. |
| `UNSUPPORTED_MEDIA_TYPE` | 415 | Non-JSON content type. |
| `INTERNAL_ERROR` | 500 | Unexpected failure. |

---

## 3. Authentication

### `POST /api/auth/register` — public

```json
{ "name": "Asha Rao", "email": "asha@example.com", "password": "Secret123" }
```

`201 Created`

```json
{ "user": { "id": "…", "name": "Asha Rao", "email": "asha@example.com", "role": "USER" } }
```

- Public registration always creates `USER`; any client-supplied role is ignored.
- Duplicate email (case-insensitive) → `409 EMAIL_EXISTS`.
- Passwords are Argon2id hashes; hashes are never returned.

### `POST /api/auth/login` — public

```json
{ "email": "asha@example.com", "password": "Secret123" }
```

`200 OK`

```json
{
  "access_token": "<jwt>",
  "token_type": "bearer",
  "expires_in": 900,
  "user": { "id": "…", "name": "Asha Rao", "email": "asha@example.com", "role": "USER" }
}
```

Also sets `refresh_token` as an HttpOnly cookie (`Path=/api/auth`, `SameSite=Lax`,
`Secure` in production, 7-day lifetime).

### `GET /api/auth/csrf` — public/safe

Returns a CSRF token for the cookie-based endpoints.

```json
{ "csrf_token": "<token>" }
```

Also sets a non-HttpOnly `csrf_token` cookie for double-submit verification.

### `POST /api/auth/refresh` — refresh cookie + CSRF

Returns only a new access token; the refresh token is **not** rotated.

```json
{ "access_token": "<jwt>", "token_type": "bearer", "expires_in": 900 }
```

Missing/expired refresh cookie → `401 UNAUTHENTICATED`.
Missing/invalid CSRF → `403 CSRF_FAILED`.

### `POST /api/auth/logout` — refresh cookie + CSRF

Clears the refresh cookie. `204 No Content`. The client drops its in-memory
access token. No server-side session store.

### `GET /api/auth/me` — Bearer

```json
{ "user": { "id": "…", "name": "…", "email": "…", "role": "USER" } }
```

---

## 4. Events

Read endpoints are public. All writes require an ADMIN Bearer token.

| Method | Path | Access | Purpose |
|---|---|---|---|
| GET | `/api/event-categories` | public | List the four categories. |
| POST | `/api/events` | admin | Create event. |
| GET | `/api/events` | public | List upcoming active events. |
| GET | `/api/events/search` | public | Search/filter. |
| GET | `/api/events/{id}` | public | Event detail. |
| PUT | `/api/events/{id}` | admin | Full update with `version`. |
| DELETE | `/api/events/{id}` | admin | Soft-delete + cancel bookings. |
| POST | `/api/events/{id}/add-seats` | admin | Add seats. |

### Create event

```json
{
  "event_code": "EVT-2026-001",
  "name": "Summer Jazz Night",
  "venue": "Open Air Arena",
  "category": "Music Concerts",
  "start_at": "2026-07-01T18:00:00Z",
  "end_at": "2026-07-01T22:00:00Z",
  "ticket_price": 250,
  "total_seats": 200
}
```

`201 Created`

```json
{
  "id": "…",
  "event_code": "EVT-2026-001",
  "name": "Summer Jazz Night",
  "venue": "Open Air Arena",
  "category": "Music Concerts",
  "start_at": "2026-07-01T18:00:00Z",
  "end_at": "2026-07-01T22:00:00Z",
  "ticket_price": 250,
  "total_seats": 200,
  "available_seats": 200,
  "version": 1,
  "created_at": "…",
  "updated_at": "…",
  "deleted_at": null
}
```

Rules:
- `category ∈ {Movies, Sports, Music Concerts, Conference}`.
- `start_at` must be in the future.
- `end_at > start_at`.
- `total_seats` 1–500; `available_seats` is server-set to `total_seats`.
- Client must not send `available_seats`; doing so → `422 VALIDATION_ERROR`.
- Duplicate code → `409 EVENT_CODE_EXISTS`.
- Venue overlap → `409 VENUE_OVERLAP`.

### Update event

`PUT` is a full representation of writable fields plus the current `version`:

```json
{
  "event_code": "EVT-2026-001",
  "name": "Summer Jazz Night — Encore",
  "venue": "Open Air Arena",
  "category": "Music Concerts",
  "start_at": "2026-07-01T19:00:00Z",
  "end_at": "2026-07-01T23:00:00Z",
  "ticket_price": 275,
  "total_seats": 250,
  "version": 3
}
```

`200 OK` with the updated event and `version + 1`.
- Stale `version` → `409 STALE_EVENT_VERSION`.
- Event already started → `409 EVENT_STARTED`.
- `total_seats` cannot be reduced below sold seats.

### Delete event (admin cancellation)

`DELETE /api/events/{id}` → `204 No Content`.

- Soft-deletes the event (`deleted_at`).
- Cancels every `CONFIRMED` booking for the event (`CANCELLED`, `cancelled_at`).
- Restores those bookings’ `tickets` to `available_seats`.
- Preserves booking history.
- Blocked after start → `409 EVENT_STARTED`.
- Second delete → `404 NOT_FOUND`.

### Add seats

```json
{ "seats": 50 }
```

`200 OK` with the updated event. `seats` must be a positive integer; resulting
`total_seats` ≤ 500 → otherwise `409 CAPACITY_EXCEEDED`. Blocked after start →
`409 EVENT_STARTED`.

### List and search

`GET /api/events` returns upcoming, non-deleted events.

`GET /api/events/search` query parameters:

| Param | Meaning |
|---|---|
| `name` | case-insensitive contains |
| `venue` | case-insensitive contains |
| `category` | exact match |
| `start_from`, `start_to` | event start range |
| `min_price`, `max_price` | ticket price range |
| `page` | 1-based, default 1 |
| `limit` | default 20, max 100 |
| `sort` | default `start_at asc` |

Response:

```json
{ "items": [ ... ], "page": 1, "limit": 20, "total": 0 }
```

Invalid ranges (e.g. `min_price > max_price`, `start_from > start_to`) →
`422 VALIDATION_ERROR`.

---

## 5. Bookings

| Method | Path | Access | Purpose |
|---|---|---|---|
| POST | `/api/events/{id}/book` | user | Book tickets. |
| GET | `/api/bookings/me` | user | Own booking history. |
| POST | `/api/bookings/{id}/cancel` | owner | Cancel own booking. |

### Book tickets

```
POST /api/events/{event_id}/book
Authorization: Bearer <access_token>
Idempotency-Key: 550e8400-e29b-41d4-a716-446655440000

{ "tickets": 2 }
```

`201 Created` for a new booking; `200 OK` for an idempotent replay.

```json
{
  "id": "…",
  "event_id": "…",
  "tickets": 2,
  "unit_price": 250,
  "total_price": 500,
  "status": "CONFIRMED",
  "booked_at": "2026-06-01T10:00:00Z",
  "cancelled_at": null
}
```

Rules:
- `tickets` integer ≥ 1; otherwise `422`.
- `tickets ≤ available_seats`; otherwise `409 INSUFFICIENT_SEATS`.
- Event not started and not soft-deleted; otherwise `409 EVENT_STARTED` /
  `404 NOT_FOUND`.
- `unit_price` snapshots `events.ticket_price`; `total_price` is computed by
  FastAPI (`unit_price * tickets`) and inserted.
- Same key + same fingerprint → replay original (`200`), no new booking, no
  second deduction.
- Same key + different fingerprint → `409 IDEMPOTENCY_CONFLICT`.
- Missing/malformed key → `422 VALIDATION_ERROR`.

### My bookings

`GET /api/bookings/me` → the caller’s bookings, including cancelled ones, with
current event name/venue/start/end and a cancellation-eligibility flag.

```json
{
  "items": [
    {
      "id": "…",
      "event": { "id": "…", "name": "…", "venue": "…", "start_at": "…", "end_at": "…" },
      "tickets": 2,
      "unit_price": 250,
      "total_price": 500,
      "status": "CONFIRMED",
      "booked_at": "…",
      "cancelled_at": null,
      "can_cancel": true
    }
  ]
}
```

### Cancel booking

`POST /api/bookings/{id}/cancel` → `200 OK` with the updated booking.

- Owner only. A non-owner receives `404 NOT_FOUND` (no existence disclosure).
- Not already `CANCELLED` → otherwise `409 BOOKING_ALREADY_CANCELLED`.
- Before event start → otherwise `409 EVENT_STARTED`.
- Restores `tickets` to `available_seats` exactly once.
- A booking for a soft-deleted event may be cancelled only if it is still
  `CONFIRMED` and the event has not started.

---

## 6. Status-code summary

| Situation | Status |
|---|---|
| Create | 201 |
| Read/update/replay/cancel | 200 |
| Delete/logout | 204 |
| Validation | 422 |
| Auth | 401 |
| Role/CSRF | 403 |
| Missing / non-owner | 404 |
| Method | 405 |
| Business conflict | 409 |
| Unsupported media | 415 |
| Unexpected | 500 |
