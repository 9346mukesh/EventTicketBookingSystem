# Architecture Decision Records

Fresh ADR set created in Part 0 to replace the unavailable ADR-001…011 originals
(see [O-10](../part-0-signoff.md)). Each ADR maps to entries in the
[decision register](../decisions.md).

| ADR | Title | Decision IDs |
|---|---|---|
| [001](001-modular-monolith.md) | Modular monolith | D-01 |
| [002](002-technology-stack.md) | Technology stack | D-02…D-05 |
| [003](003-database-as-source-of-truth.md) | Database as source of truth | D-06…D-08, D-19 |
| [004](004-deterministic-booking.md) | Deterministic booking | D-09, D-10 |
| [005](005-idempotent-booking.md) | Idempotent booking | D-11…D-15 |
| [006](006-row-locking-and-lock-order.md) | Row locking and lock order | D-16, D-17 |
| [007](007-database-clock-authority.md) | Database clock authority | D-18 |
| [008](008-venue-overlap-constraint.md) | Venue overlap constraint | D-19 |
| [009](009-optimistic-event-updates.md) | Optimistic event updates | D-20 |
| [010](010-access-and-refresh-tokens.md) | Access and refresh token auth | D-21…D-24, D-26 |
| [011](011-csrf-and-origin.md) | CSRF, origins and topology | D-25, D-27, D-29 |
| [012](012-admin-event-cancellation.md) | Admin event cancellation | D-34 |
| [013](013-computed-total-price.md) | Application-computed total price | D-30, D-31 |

Status of all thirteen: **Approved** (Part 0 closed 2026-12-12).

New decisions take ADR-014 onward and cite their `D-xx`.
