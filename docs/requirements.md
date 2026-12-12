# Requirements & Traceability

Requirement IDs are stable and should be referenced by tests and commits.

**Source-of-truth order:** `RTM.md` → `DDD.md` → `AGENTS.md` → supporting docs.

---

## 1. Assignment facts

- **Kata:** TDD Kata: Event Ticket Booking System (Incubyte).
- **Nature:** Full-stack REST API + persistent database + React SPA + tests +
  Git history + documented AI use.
- **Fresh repository [REQUIRED]:** first commit dated after the assessment was
  received; no reuse of earlier katas.
- **Plagiarism [REQUIRED]:** submitted code must be the candidate’s own; AI
  assistance is allowed and must be disclosed.

### Technology constraints [REQUIRED]

| Area | Requirement | Our choice |
|---|---|---|
| Backend | Node/TS, Python (Django/FastAPI), or Ruby | Python + FastAPI |
| Database | Real database, not in-memory | PostgreSQL |
| Auth | Register/login, token-based, protect endpoints | JWT access + refresh cookie |
| Frontend | HTML5 + CSS3 + Tailwind + React SPA | React 19 + JavaScript + Vite |

---

## 2. Actors

### USER
Register/log in, browse/search events, book tickets, view own bookings, cancel
own eligible bookings. Cannot manage events, add seats, cancel others’
bookings, or self-assign ADMIN.

### ADMIN
Create/update/soft-delete events, add seats. Can cancel an event, which cancels
its confirmed bookings. Cannot book, use My Bookings, or cancel an individual
customer booking. Exactly one ADMIN exists (seeded).

Roles come from the database, never from client input.

---

## 3. API requirements

| ID | Method | Path | Access | Behaviour |
|---|---|---|---|---|
| REQ-API-01 | POST | `/api/auth/register` | public | Register `{name,email,password}` as USER. |
| REQ-API-02 | POST | `/api/auth/login` | public | Return access token + set refresh cookie. |
| REQ-API-03 | POST | `/api/auth/refresh` | refresh cookie + CSRF | New access token. |
| REQ-API-04 | POST | `/api/auth/logout` | refresh cookie + CSRF | Clear refresh cookie. |
| REQ-API-05 | GET | `/api/auth/me` | Bearer | Current user. |
| REQ-API-06 | GET | `/api/auth/csrf` | public/safe | CSRF token for cookie endpoints. |
| REQ-API-07 | GET | `/api/event-categories` | public | Four categories. |
| REQ-API-08 | POST | `/api/events` | admin | Create event. |
| REQ-API-09 | GET | `/api/events` | public | Upcoming active events. |
| REQ-API-10 | GET | `/api/events/search` | public | Filters. |
| REQ-API-11 | GET | `/api/events/{id}` | public | Event detail. |
| REQ-API-12 | PUT | `/api/events/{id}` | admin | Full update with `version`. |
| REQ-API-13 | DELETE | `/api/events/{id}` | admin | Soft-delete + cancel bookings. |
| REQ-API-14 | POST | `/api/events/{id}/add-seats` | admin | Add seats. |
| REQ-API-15 | POST | `/api/events/{id}/book` | user | Book `{tickets}` + `Idempotency-Key`. |
| REQ-API-16 | GET | `/api/bookings/me` | user | Own booking history. |
| REQ-API-17 | POST | `/api/bookings/{id}/cancel` | owner | Cancel own booking. |

### Event fields [REQUIRED]

Unique ID, unique event code, name, venue, category, start and end time, ticket
price, total seats, available seats, version, deletion marker.

### Categories

`Movies`, `Sports`, `Music Concerts`, `Conference`.

---

## 4. Business rules and acceptance criteria

| ID | Rule | Acceptance |
|---|---|---|
| REQ-BR-01 | Unique event code | Create/update duplicate → 409, nothing persisted. |
| REQ-BR-02 | Ticket count integral | `tickets` integer ≥ 1; otherwise 422. |
| REQ-BR-03 | Ticket count ≤ available | Oversize → 409, inventory unchanged. |
| REQ-BR-04 | No past events | Started event cannot be booked → 409. |
| REQ-BR-05 | Booking record | user, event, tickets, unit_price, total_price, booked_at, status. |
| REQ-BR-06 | Cancellation ownership | Owner only; non-owner → 404. |
| REQ-BR-07 | Cancellation deadline | Before start; otherwise 409. |
| REQ-BR-08 | Inventory restoration | Cancelled tickets return to available seats. |
| REQ-BR-09 | No double cancel | Second cancel → 409, no second restore. |
| REQ-BR-10 | Event lifecycle | Future-only creation; update/add-seats/delete blocked after start. |
| REQ-BR-11 | Admin event cancellation | Confirmed bookings cancelled; seats restored once; history preserved. |
| REQ-BR-12 | Single admin | Partial unique index; seeded once. |
| REQ-BR-13 | Idempotent booking | Same key/payload replay; changed payload 409. |
| REQ-BR-14 | Total price | FastAPI computes `unit_price * tickets`; DB check enforces it. |

---

## 5. Frontend requirements [REQUIRED]

- SPA using React + Tailwind + HTML5/CSS3.
- Registration (name/email/password) and login forms.
- Homepage listing upcoming events; search/filter.
- Book control with quantity; disabled when sold out or started.
- My Bookings with cancel on eligible bookings.
- Admin UI: create/update/delete events, add seats.
- Admin event deletion communicates that bookings are cancelled.
- Access token kept in memory; refresh on reload.
- Responsive, accessible, clear loading/error/empty states.

---

## 6. Process requirements [REQUIRED]

- TDD Red-Green-Refactor, visible in history.
- Clean code, SOLID, expressive naming, comments for *why*.
- Frequent descriptive commits with conventional prefixes.
- AI co-author trailer on every AI-assisted commit.
- README with “My AI Usage”, setup, screenshots, test report.
- Full unedited AI sessions in `prompts/`.

Details: [ai-and-git.md](ai-and-git.md), [roadmap.md](roadmap.md).

---

## 7. Deliverables checklist

- [ ] Public repo link or verified Git bundle.
- [ ] README: explanation, setup, screenshots, My AI Usage, test report.
- [ ] `prompts/` complete and unedited.
- [ ] TDD history visible.
- [ ] (Optional) deployed link.

---

## 8. Resolved discrepancies

| # | Resolution |
|---|---|
| C-1 | Event reads are public; writes and bookings are protected. |
| C-2 | Assignment “date and time” maps to `start_at`; `end_at` added. |
| C-3 | Idempotency is an approved additive requirement. |
| C-4 | Cancellation adds ownership, no-double-cancel, DB-clock authority. |
| C-5 | Single admin created by the seed script. |
| C-6 | Duplicate event code rejected on update as well as create. |
| C-7 | `tickets` replaces `ticket_count`; `total_price` is app-computed. |
| C-8 | Admin event cancellation cascades to bookings. |
| C-9 | Frontend is JavaScript, not TypeScript. |
