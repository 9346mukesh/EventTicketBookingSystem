# ADR-009: Optimistic event updates

- Status: Approved
- Decision: D-20

## Context
Two administrators (or two browser tabs) can load the same event and submit
updates. Last-write-wins silently loses one editor's changes.

## Decision
Every event carries an integer `version`. `PUT /api/events/{id}` requires the
client's current `version`. The update succeeds only when the stored version
matches; it writes `version = version + 1`. A mismatch returns
`409 STALE_EVENT_VERSION`.

Inventory changes (booking, cancellation, add-seats) are protected separately by
pessimistic event-row locking (ADR-006).

## Consequences
- Positive: no silent lost updates; explicit conflict surfaced to the admin.
- Negative: clients must send and refresh `version`.
- Follow-up: API tests for stale and concurrent updates.

## Alternatives considered
Last-write-wins (rejected: data loss), pessimistic locking for edits (blocks
readers unnecessarily and requires holding locks across user think-time).
