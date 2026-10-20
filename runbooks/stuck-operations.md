# Stuck operations

Owner: #03 · runtime surfaces #01 / #08

## Current state

Process-local semaphore + 1s worker; a dead process loses its in-flight work (documented
limitation).

## Target framework

- Durable jobs with idempotency keys.
- Reconcile desired vs observed state.
- **Ambiguous-outcome protocol: look up by idempotency key / tenant label before any
  retry** (never double-create).
- Stuck taxonomy — each mapped to *safe retry* or *stop + investigate*:
  - timeout
  - failed dependency
  - malformed status
  - collision
  - stale health

## Stop conditions

- Never delete tenant state to unstuck an operation — that is a retirement, not a
  recovery (see `retirement.md`).

## Change rule

#03 confirms the durable-job protocol; #01/#08 confirm their runtime surfaces. Any
weakening of a stop condition requires an ADR.
