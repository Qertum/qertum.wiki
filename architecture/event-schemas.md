# Event schemas

Owner: #12 (envelope, **binding**) · durable delivery #03.

## Current state

The demo has no event system: no durable operations, no webhooks, no audit table. Events
are not yet a real surface; this document fixes the schema so every later surface builds
on one envelope.

## Target framework

**The envelope is binding from this issue** (ADR 0003; design spec §6.2). The one field
set used across web requests, durable operations, Azure deployments, VM agent messages,
Qertum runtime verification, payment events, logs, and audit events:

```json
{
  "schemaVersion": 1,
  "eventId": "uuidv7, unique per event",
  "correlationId": "uuidv7, per operation",
  "tenantId": "qtr... | omitted for platform-scoped events",
  "occurredAt": "ISO-8601 UTC",
  "source": "web|worker|runtime|payment|azure|vm-agent|admin",
  "type": "ca.instance.provisioning.failed",
  "idempotencyKey": "optional; required for events carrying external effects",
  "payload": { }
}
```

- Event type naming: dot-separated, past tense (`<domain>.<entity>.<past-tense-action>`).
- **Catalog framework** (derived from issue texts — entries are confirmed by the owning
  issue, not invented):
  - billing events — #03 (catch-up), #04 (provider events / webhooks)
  - provisioning + runtime-verification events — #01
  - tenant auth/audit events — #02
  - Azure deployment + VM-agent messages — #07 / #08
  - retirement / purge events — #09

## Stable invariants

- One envelope for all surfaces.
- Events never carry secret values (references only).
- Provider event IDs are persisted for deduplication.
- All timestamps UTC.

## Change rule

#03 selects the transport (database-backed queue or another durable queue per its text)
and files the transport ADR. Changes to the envelope or an invariant require an ADR.
