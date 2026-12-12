# ADR-008: Venue overlap constraint

- Status: Approved
- Decision: D-19
- Related: ADR-003

## Context
Two active events scheduled in the same venue at overlapping times would make
the catalogue nonsensical and could allow double-selling of physical capacity.
Application-only checks are race-prone: two concurrent inserts can both pass.

## Decision
PostgreSQL enforces a GIST exclusion constraint over active rows:

```sql
EXCLUDE USING gist (
  LOWER(BTRIM(venue)) WITH =,
  TSTZRANGE(start_at, end_at, '[)') WITH &&
) WHERE (deleted_at IS NULL)
```

- Venue comparison is case-insensitive and whitespace-trimmed via `LOWER(BTRIM(...))`.
- Time ranges are half-open `[start_at, end_at)`, so back-to-back events are allowed.
- Soft-deleted rows are excluded, allowing the slot to be reused.

## Consequences
- Positive: concurrent overlapping inserts cannot commit; no application
  bookkeeping required.
- Negative: needs the `btree_gist` extension and real PostgreSQL in tests.
- Follow-up: integration tests must cover concurrent overlapping inserts.

## Alternatives considered
Application-level overlap check (race-prone), unique venue+date (too coarse:
forbids legitimate multiple events in one day).
