# Open Items

**Status:** No open items. Part 0 closed on 2026-12-12.

Every former item was resolved in [part-0-signoff.md](part-0-signoff.md) and
[decisions.md](decisions.md). This file remains as the resolution log.

---

## Resolution log

| Former item | Resolution |
|---|---|
| O-01 refresh grace/theft | Not applicable: no refresh rotation or server session store (D-24). |
| O-02 password/throttling | Argon2id; min 8; 5 failures/15 min (D-22, auth-security). |
| O-03 registration contract | `{name,email,password}` → 201 `{user}`, no auto-login (D-21, API §3). |
| O-04 idempotency storage | On `bookings`; unique `(user_id, idempotency_key)`; no TTL (D-11…D-15). |
| O-05 error catalogue | Finalized in `api-contract.md` §2 (D-35). |
| O-06 reconciliation | Query compares `available_seats` with `total_seats - SUM(tickets for CONFIRMED)`. |
| O-07 delete lifecycle | Soft-delete + cancel confirmed bookings + restore seats; blocked after start (D-34). |
| O-08 API details | Finalized in `api-contract.md` (D-35, D-27). |
| O-09 exact schema | Finalized in `DDD.md` and `database.md` (D-06, D-30, D-31). |
| O-10 ADR reconciliation | Fresh ADR set in `adr/` mapping D-01…D-38 (D-36…D-38). |
| O-11 duplicate code on update | Explicitly tested; 409. |
| O-12 public vs protected reads | Public read, protected write (D-27). |
| O-13 first admin | One-time seed; maximum one admin (D-32). |
| O-14 sold-out/started | `available_seats == 0`; `start_at <= now`; server authoritative. |
| O-15 per-booking cap | No extra cap beyond `available_seats`. |
| O-16 price representation | Integer whole currency units (D-08). |

---

## New items discovered and resolved in Part 0

| Item | Resolution |
|---|---|
| Admin event cancellation | D-34; cascade bookings + restore seats. |
| `ticket_count` vs `tickets` | `tickets` everywhere (D-30). |
| Generated `total_price` | FastAPI computes/inserts; DB check (D-31). |
| Category set | `Movies`, `Sports`, `Music Concerts`, `Conference` (D-33). |
| Seed content | 1 admin, 10 users, 4 categories, 7–10 events each (D-36). |
| Frontend language | JavaScript (D-03). |
| Docs path | `docs/` (D-37). |
| SAD truncation / Output 4 | SAD non-authoritative; Output 4 unavailable (D-38). |

---

## Phase 1 remediation (resolved 2026-12-12)

| Item | Resolution |
|---|---|
| Documentation inconsistencies | Aligned stale headings and Phase 1 status; `AGENTS.md`, `docs/ai-and-git.md`, and `docs/roadmap.md` now use the valid trailer. |
| AI co-author identity | Trailer changed to `Co-authored-by: OpenCode <opencode@users.noreply.github.com>`; existing commit messages rewritten. |
| Backend dependency locking | `backend/requirements.txt` now pins every installed package to an exact version. |
| PostgreSQL in CI | GitHub Actions starts a PostgreSQL 16 service, sets `DATABASE_URL`, verifies connectivity with psycopg, and passes both jobs. |
| Configuration and error tests | Added strict URL/secret/TTL/production-cookie settings tests and full error-envelope handler tests (25 backend tests). |

---

## Cross-references

- [part-0-signoff.md](part-0-signoff.md)
- [decisions.md](decisions.md)
