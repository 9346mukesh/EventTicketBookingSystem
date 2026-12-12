# Booking, Idempotency & Concurrency

The highest-risk area. Nothing here is implemented yet.

---

## 1. Standard booking outcome

**A booking succeeds whenever all validation and inventory checks pass.** No
payment simulation, no random failure rate.

Order: authentication → authorization → request validation → event eligibility →
inventory → successful transaction.

---

## 2. Booking sequence

1. Customer sends event id, `{ "tickets": n }`, `Idempotency-Key`.
2. Authenticate the user (Bearer access token).
3. Validate `tickets` is an integer ≥ 1.
4. Validate `Idempotency-Key` is a UUID.
5. Compute SHA-256 fingerprint of the normalized request
   `(user_id, event_id, tickets)`.
6. Open the transaction.
7. Lock the event row (`SELECT ... FOR UPDATE`).
8. Re-check eligibility with `clock_timestamp()` and soft-delete state.
9. Check `tickets <= available_seats`.
10. Snapshot `unit_price = events.ticket_price`.
11. Compute `total_price = unit_price * tickets` in FastAPI.
12. `INSERT` the booking with `tickets`, `unit_price`, `total_price`, status
    `CONFIRMED`, `idempotency_key`, `request_hash`.
13. `UPDATE events SET available_seats = available_seats - tickets`.
14. Commit.
15. Return `201` (new) or the original result with `200` (replay).

Steps 6–14 are one transaction: commit together or roll back together.

`total_price` is a normal `BIGINT` column written by FastAPI; the database holds
`CHECK (total_price = unit_price * tickets)`.

---

## 3. Idempotency

- Header `Idempotency-Key: <UUID>`, required.
- Unique per user: `UNIQUE (user_id, idempotency_key)`.
- Fingerprint: SHA-256 of `{ user_id, event_id, tickets }`.

| Case | Behaviour |
|---|---|
| Same key, same fingerprint | Replay original booking (`200`); no new row, no second deduction. |
| Same key, different fingerprint | `409 IDEMPOTENCY_CONFLICT`; no booking. |
| Missing/malformed key | `422 VALIDATION_ERROR`. |
| Transaction rolled back | Claim rolls back; retry evaluated fresh. |
| Concurrent duplicates | DB unique constraint + transaction coordination → one booking. |

Storage: the key and hash live on `bookings`; no separate table and no TTL. A
rolled-back insert frees the claim naturally.

Client rule: new UUID for each new booking; reuse the same UUID only when
retrying the same logical request.

---

## 4. Locking rules

- **Event-first lock order everywhere.**
- Booking: lock event, then insert booking/decrement.
- Cancellation: lock event, then booking.
- Admin event cancellation: lock event, then all confirmed bookings.
- Add seats: lock event.
- Deadlock → bounded retry.

```sql
SELECT * FROM events WHERE id = :event_id FOR UPDATE;
```

---

## 5. Race-condition playbook

| # | Scenario | Risk | Solution |
|---|---|---|---|
| 5.1 | Last seat, two buyers | Oversell | Event `FOR UPDATE`; second waits, re-reads, one wins, other `409 INSUFFICIENT_SEATS`. |
| 5.2 | Decrement then insert fails | Inconsistent inventory | One transaction; rollback both. |
| 5.3 | Add-seats vs booking | Lost update | Both lock the event row. |
| 5.4 | Double cancel | Seats restored twice | Lock event then booking; re-read; restore only on `CONFIRMED → CANCELLED`. |
| 5.5 | Cancel vs booking | Inventory race/deadlock | Same event-first order. |
| 5.6 | Event starts while waiting | Late booking | Re-check `clock_timestamp()` after the lock. |
| 5.7 | Two admins edit | Lost update | Optimistic `version`. |
| 5.8 | Overlapping venue events | Schedule conflict | GIST exclusion constraint. |
| 5.9 | Admin event cancel vs user cancel | Double restore | Event-first lock; only `CONFIRMED` rows transition once. |
| 5.10 | Event starts during admin cancel | Delete after start | Trigger rejects; map to `409 EVENT_STARTED`. |

---

## 6. Database clock

After acquiring the lock, evaluate boundaries with `clock_timestamp()`. The
application clock is not authoritative.

---

## 7. User cancellation

1. Authenticate; load booking.
2. If not owner → `404 NOT_FOUND` (no disclosure).
3. Lock event `FOR UPDATE`, then booking `FOR UPDATE`.
4. If already `CANCELLED` → `409 BOOKING_ALREADY_CANCELLED`.
5. If `clock_timestamp() >= start_at` → `409 EVENT_STARTED`.
6. Set `CANCELLED`, `cancelled_at`; `available_seats += tickets`.
7. Commit; `200`.

The `CONFIRMED → CANCELLED` transition is the only place seats are restored, so
a second request cannot restore twice.

---

## 8. Admin event cancellation

`DELETE /api/events/{id}`:

1. ADMIN only.
2. Lock event; reject if started (`409`).
3. Lock all `CONFIRMED` bookings for the event.
4. Sum their `tickets`.
5. Set them `CANCELLED` with `cancelled_at`.
6. `available_seats += sum`.
7. Set `deleted_at`, increment `version`.
8. Commit; `204`.

History is preserved. A second delete → `404`. Only confirmed bookings
transition, so restoration is exactly once.

---

## 9. Tests to write

Unit: ticket validation, fingerprint stability, UUID validation, price math,
eligibility, cancellation eligibility.

Integration (real Postgres): last-seat race, concurrent duplicate idempotency
keys, changed-payload conflict, rollback leaves no booking/decrement,
double-cancel restores once, cancel-vs-book, add-seats-vs-book, stale update,
venue overlap, clock-boundary, admin event cancellation cascade + double restore,
trigger rejections.

---

## 10. Cross-references

- Schema: [DDD.md](DDD.md), [database.md](database.md)
- API: [api-contract.md](api-contract.md)
- Decisions: [decisions.md](decisions.md)
