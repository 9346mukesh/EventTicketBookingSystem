# Test Case Document (TCD)
## Event Ticket Booking System

**Document Version:** 1.1 — aligned with Part 0
**Testing Type:** REST API Testing
**Backend Technology:** Python + FastAPI
**Database:** PostgreSQL
**Testing Framework:** Pytest + HTTPX
**Status:** Draft for implementation

This document lists the planned API test cases. It follows
[`RTM.md`](RTM.md) and [`api-contract.md`](api-contract.md); where older wording
differed, the approved contract wins.

---

## 1. Authentication Module

### API 1: User Registration — `POST /api/auth/register`

| TC ID | Test Scenario | Test Data / Input | Expected Result | Priority |
|---|---|---|---|---|
| AUTH_001 | Register with valid details | Valid name, email, password | User created; 201 | Critical |
| AUTH_002 | Register with existing email | Existing email | 409 `EMAIL_EXISTS` | High |
| AUTH_003 | Register with invalid email | `abc@invalid` | 422 | High |
| AUTH_004 | Register without email | Email missing | 422 | High |
| AUTH_005 | Register without password | Password missing | 422 | High |
| AUTH_006 | Register with empty body | `{}` | 422 | High |
| AUTH_007 | Register with weak password | Password below policy | 422 | Medium |
| AUTH_008 | Register with extra fields | Unknown field | Reject or ignore per strict schema policy; 422 | Medium |
| AUTH_009 | Register with SQL-injection-like input | Malicious text | Safely handled; no compromise | Critical |

### API 2: User Login — `POST /api/auth/login`

| TC ID | Test Scenario | Test Data / Input | Expected Result | Priority |
|---|---|---|---|---|
| AUTH_010 | Login with valid credentials | Registered email + password | 200; access token in body + refresh HttpOnly cookie | Critical |
| AUTH_011 | Login with wrong password | Valid email, wrong password | 401 | High |
| AUTH_012 | Login with unknown email | Unknown email | 401 | High |
| AUTH_013 | Login without email | Missing email | 422 | High |
| AUTH_014 | Login without password | Missing password | 422 | High |
| AUTH_015 | Login with empty body | `{}` | 422 | High |
| AUTH_016 | Verify access token | Valid login | Valid signature, issuer, audience, expiry | High |
| AUTH_017 | Verify password storage | Inspect stored user | Hash only, never plaintext | Critical |
| AUTH_018 | Refresh with valid cookie + CSRF | Cookie + `X-CSRF-Token` | New access token; 200 | High |
| AUTH_019 | Refresh without CSRF | Cookie, no CSRF header | 403 `CSRF_FAILED` | High |
| AUTH_020 | Logout clears cookie | Cookie + CSRF | 204; refresh cookie cleared | High |

---

## 2. Event Management Module

### API 3: Create Event — `POST /api/events`

| TC ID | Test Scenario | Test Data / Input | Expected Result | Priority |
|---|---|---|---|---|
| EVENT_001 | Admin creates valid event | Valid payload | 201 | Critical |
| EVENT_002 | USER attempts create | User token | 403 | Critical |
| EVENT_003 | Unauthenticated create | No token | 401 | Critical |
| EVENT_004 | Duplicate event code | Existing code | 409 `EVENT_CODE_EXISTS` | High |
| EVENT_005 | Missing event code | — | 422 | High |
| EVENT_006 | Missing name | — | 422 | High |
| EVENT_007 | Negative ticket price | `-10` | 422 | High |
| EVENT_008 | Client supplies `available_seats` | `available_seats: -5` | Reject; 422 | High |
| EVENT_009 | Zero total seats | `total_seats: 0` | 422 | High |
| EVENT_010 | Invalid date format | Invalid `start_at`/`end_at` | 422 | High |
| EVENT_011 | Invalid category | Not one of four | 422 | High |
| EVENT_012 | Missing required fields | Partial payload | 422 | High |

### API 4: List Upcoming Events — `GET /api/events`

| TC ID | Test Scenario | Expected Result | Priority |
|---|---|---|---|
| EVENT_013 | Retrieve upcoming events | 200; upcoming active events | Critical |
| EVENT_014 | No upcoming events | 200; empty list | High |
| EVENT_015 | Past events excluded | Only upcoming returned | High |
| EVENT_016 | Response fields | Required attributes present | High |
| EVENT_017 | Sold-out event appears | `available_seats = 0` | Medium |
| EVENT_018 | Invalid pagination | 422 | Medium |

### API 5: Search — `GET /api/events/search`

| TC ID | Test Scenario | Expected Result | Priority |
|---|---|---|---|
| EVENT_019 | Search by name | Matching events | High |
| EVENT_020 | Search by venue | Matching venue | High |
| EVENT_021 | Filter by category (`Movies`) | Matching category | High |
| EVENT_022 | Date range | Events in range | High |
| EVENT_023 | Price range | Events in range | High |
| EVENT_024 | No matches | 200; empty list | Medium |
| EVENT_025 | Combined filters | All filters satisfied | High |
| EVENT_026 | `min_price > max_price` | 422 | Medium |
| EVENT_027 | `start_from > start_to` | 422 | Medium |
| EVENT_028 | Special characters | Safely handled | Medium |

### API 6: Update Event — `PUT /api/events/{id}`

| TC ID | Test Scenario | Expected Result | Priority |
|---|---|---|---|
| EVENT_029 | Admin updates with correct `version` | 200; version + 1 | Critical |
| EVENT_030 | USER attempts update | 403 | Critical |
| EVENT_031 | Nonexistent event | 404 | High |
| EVENT_032 | Duplicate code on update | 409 `EVENT_CODE_EXISTS` | High |
| EVENT_033 | Negative price | 422 | High |
| EVENT_034 | No authentication | 401 | Critical |
| EVENT_035 | Update using its own existing code | 200 | High |
| EVENT_036 | Stale `version` | 409 `STALE_EVENT_VERSION` | High |
| EVENT_037 | Update after event start | 409 `EVENT_STARTED` | High |

### API 7: Delete Event — `DELETE /api/events/{id}`

| TC ID | Test Scenario | Expected Result | Priority |
|---|---|---|---|
| EVENT_038 | Admin deletes future event | 204; soft-deleted | High |
| EVENT_039 | USER attempts delete | 403 | Critical |
| EVENT_040 | Delete nonexistent event | 404 | High |
| EVENT_041 | Delete without auth | 401 | Critical |
| EVENT_042 | Delete event with confirmed bookings | Bookings `CANCELLED`; seats restored; 204 | High |
| EVENT_043 | Seats restored exactly once | Inventory back to `total_seats` | High |
| EVENT_044 | Second delete | 404 | High |
| EVENT_045 | Delete after event start | 409 `EVENT_STARTED` | High |
| EVENT_046 | Booking history after cancellation | History preserved | High |

---

## 3. Ticket Booking Module

### API 8: Book Tickets — `POST /api/events/{id}/book`

Requires `Idempotency-Key: <uuid>`.

| TC ID | Test Scenario | Test Data / Input | Expected Result | Priority |
|---|---|---|---|---|
| BOOK_001 | Book one ticket | `tickets=1` | 201; `CONFIRMED` | Critical |
| BOOK_002 | Book multiple tickets | `tickets=3` | 201; seats −3 | Critical |
| BOOK_003 | Exceed availability | available 2, request 3 | 409 `INSUFFICIENT_SEATS`; unchanged | High |
| BOOK_004 | Zero tickets | `tickets=0` | 422 | High |
| BOOK_005 | Negative tickets | `tickets=-2` | 422 | High |
| BOOK_006 | Fractional tickets | `tickets=1.5` | 422 | High |
| BOOK_007 | Missing ticket count | `{}` | 422 | High |
| BOOK_008 | Sold-out event | available 0 | 409 `INSUFFICIENT_SEATS` | High |
| BOOK_009 | Past event | started event | 409 `EVENT_STARTED` | High |
| BOOK_010 | Nonexistent event | invalid id | 404 | High |
| BOOK_011 | No authentication | no token | 401 | Critical |
| BOOK_012 | Total price | price 500, tickets 2 | `total_price=1000` | High |
| BOOK_013 | Price snapshot | price changes later | Original `unit_price` kept | High |
| BOOK_014 | Booking status | success | `CONFIRMED` | High |
| BOOK_015 | Inventory decrease | success | `available_seats` decreases | High |
| BOOK_016 | Rejected booking | invalid request | inventory unchanged | High |
| BOOK_017 | Concurrent last seats | two users, last seats | no oversell; one succeeds | Critical |
| BOOK_018 | Same key + same payload | repeat request | 200 replay; one booking | Critical |
| BOOK_019 | Same key + different payload | changed tickets | 409 `IDEMPOTENCY_CONFLICT` | Critical |
| BOOK_020 | Missing idempotency key | no header | 422 | High |
| BOOK_021 | Invalid idempotency key | not a UUID | 422 | High |
| BOOK_022 | Concurrent duplicate key | two identical requests | one booking; one deduction | Critical |
| BOOK_023 | Failed transaction | forced failure | claim rolled back; retry allowed | Critical |

### API 9: Add Seats — `POST /api/events/{id}/add-seats`

| TC ID | Test Scenario | Expected Result | Priority |
|---|---|---|---|
| SEAT_001 | Admin adds 50 seats | 200; total/available +50 | High |
| SEAT_002 | USER attempts | 403 | High |
| SEAT_003 | Zero seats | 422 | High |
| SEAT_004 | Negative seats | 422 | High |
| SEAT_005 | Fractional seats | 422 | High |
| SEAT_006 | Missing seat count | 422 | High |
| SEAT_007 | Nonexistent event | 404 | High |
| SEAT_008 | No authentication | 401 | High |
| SEAT_009 | Exceed 500 capacity | 409 `CAPACITY_EXCEEDED` | High |
| SEAT_010 | Add after event start | 409 `EVENT_STARTED` | High |

### API 10: Get My Bookings — `GET /api/bookings/me`

| TC ID | Test Scenario | Expected Result | Priority |
|---|---|---|---|
| BOOK_024 | Retrieve own bookings | 200; own list | Critical |
| BOOK_025 | No bookings | 200; empty list | High |
| BOOK_026 | Ownership isolation | Only caller's bookings | Critical |
| BOOK_027 | Booking details | event, tickets, unit_price, total_price, status | High |
| BOOK_028 | No authentication | 401 | Critical |
| BOOK_029 | Cancelled bookings appear | `CANCELLED` visible | High |

---

## 4. Booking Cancellation Module

### API 11: Cancel Booking — `POST /api/bookings/{id}/cancel`

| TC ID | Test Scenario | Expected Result | Priority |
|---|---|---|---|
| CANCEL_001 | Owner cancels confirmed booking | 200; `CANCELLED` | Critical |
| CANCEL_002 | Non-owner cancels | 404 `NOT_FOUND` | Critical |
| CANCEL_003 | Nonexistent booking | 404 | High |
| CANCEL_004 | No authentication | 401 | Critical |
| CANCEL_005 | Cancel after event start | 409 `EVENT_STARTED` | High |
| CANCEL_006 | Cancel already cancelled | 409 `BOOKING_ALREADY_CANCELLED` | High |
| CANCEL_007 | Seat restoration | available + tickets | High |
| CANCEL_008 | Status change | `CANCELLED` | High |
| CANCEL_009 | Failed cancellation | status and seats unchanged | High |
| CANCEL_010 | Concurrent cancellation | one transition; one restore | Critical |
| CANCEL_011 | Cancel booking for soft-deleted event | allowed only if still `CONFIRMED` and not started | Medium |
| CANCEL_012 | Double cancel restores once | second request 409; no extra seats | Critical |

---

## 5. Cross-Cutting Security and Reliability

| TC ID | Test Scenario | Expected Result | Priority |
|---|---|---|---|
| SEC_001 | Protected endpoint without token | 401 | Critical |
| SEC_002 | Invalid access token | 401 | Critical |
| SEC_003 | Expired access token | 401 | High |
| SEC_004 | USER on admin endpoint | 403 | Critical |
| SEC_005 | Tampered user id | Cannot access another user's resources | Critical |
| SEC_006 | Malformed JSON | Controlled validation error | High |
| SEC_007 | Unsupported content type | 415 `UNSUPPORTED_MEDIA_TYPE` | Medium |
| SEC_008 | Transaction rollback | No partial seats/bookings | Critical |
| SEC_009 | Sensitive data exposure | No hashes/secrets returned | Critical |
| SEC_010 | Error envelope | Consistent structure | Medium |
| SEC_011 | Persistence | Data survives restart | High |
| SEC_012 | Concurrent booking integrity | No overselling | Critical |
| SEC_013 | CSRF on refresh/logout | Missing token → 403 | High |
| SEC_014 | Refresh cookie attributes | HttpOnly; Secure in production | High |

---

## 6. Test Execution Summary

| Module | Planned Test Cases |
|---|---:|
| Authentication | 20 |
| Event Management | 46 |
| Ticket Booking | 23 |
| Seat Management | 10 |
| Booking History | 6 |
| Booking Cancellation | 12 |
| Cross-Cutting Security and Reliability | 14 |
| **Total** | **131** |

**Note:** Status codes are the approved contract. Some negative cases may be
adjusted only by updating `api-contract.md` first.

## 7. Test Execution Results

| Metric | Result |
|---|---|
| Total Test Cases | 131 |
| Passed | To be updated |
| Failed | To be updated |
| Blocked | To be updated |
| Not Executed | To be updated |
| Pass Percentage | To be calculated |

## 8. Exit Criteria

1. All critical test cases pass.
2. All business rules are verified.
3. No unauthorized access is possible.
4. Inventory remains consistent.
5. Booking/cancellation transactions maintain integrity.
6. No critical or high-priority defects remain.
7. Results and coverage reports are documented.
