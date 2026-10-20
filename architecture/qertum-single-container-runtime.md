# Qertum single-container runtime

Owner: #01 · Status: framework (derived strictly from #01's text).

**File split**: #12 ships this framework doc. #01 ships the verified companion
[`qertum-single-container-contract.md`](qertum-single-container-contract.md) — pinned source revision and
image digest, ports, `/data` layout, required configuration, health/readiness probes,
shutdown limit, and one non-destructive certificate verification — cross-linked from
this doc.

## Current state

3s/10s time-based simulation: the instance is marked Active after a fixed delay, with a
fictional endpoint. No runtime integration of any kind.

## Target framework

From #01:

- One single-container Qertum instance per tenant; the image contains Qertum services
  **and** Redis — no separate per-tenant service or Redis containers.
- **All durable state** (SQLite database, CA keys, data-protection keys, secret storage,
  audit data) persists only on the tenant's mounted `/data` disk. Redis persistence is
  explicitly non-durable by design (CRLs regenerate on demand/refresh, ACME nonces are
  safe to lose).
- `IQertumRuntime` port: desired state, observed state, health, functional verification;
  typed IDs and outcomes; never parse human CLI output.
- Image pinned by digest; never a mutable tag for production tenant creation.
- Tenant-safe configuration generation; secrets pass through a managed runtime
  mechanism, never exposed to Blazor components, deployment history, or logs.
- SaaS users, sessions, and credentials are never copied into Qertum — Qertum users
  authenticate through Qertum's built-in IdP, separate from SaaS customer accounts.
- Health **and functional** readiness checks — a running container is not evidence the
  CA can issue/validate.
- Persist instance ID, image digest, endpoint, actual profile, last observed status,
  correlation ID, and actionable failure information.
- Idempotent lookup/reconciliation for ambiguous startup, status, and shutdown results;
  endpoint/tenant-label collision detection (typed collision error, see
  `tenant-resource-naming.md`).
- Direct runtime integration stays behind an explicit configuration flag until #03
  supplies durable execution; local demo mode works without Qertum image access or
  customer credentials.
- Active is promoted only after verified endpoint, health, and one agreed certificate
  operation.
- Shutdown/retirement behavior is defined: issued certificates, validation endpoints,
  retained records, and the data #09 needs.

## Stable invariants

- Durable state never escapes `/data`.
- "Container running" ≠ ready.
- No mutable tags for production tenant creation.
- SaaS holds no CA key material.
- SaaS users and Qertum users are separate identities.

## Change rule

#01 confirms or revises against verified behavior. Azure/VM-agent transports (#07/#08)
plug in behind the same port. Any change to a stable invariant requires an ADR.
