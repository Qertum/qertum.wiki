# Qertum single-container contract (verified)

Owner: #01 · Status: **verified** against a real runtime E2E (2026-10-14) ·
Companion to `qertum-single-container-runtime.md` (framework), which this doc
confirms against verified behavior per its change rule.

## 1. Pinned image

| Field | Value |
|---|---|
| Source repository | `calm-oy/qertum` |
| Pinned revision | `170a2c9` (2026-10-06) |
| Build | `deploy/single-container/Dockerfile` (multi-stage: 5 .NET services + Redis, supervisord) |
| Image ref (local) | `calm-oy/qertum:local` |
| Built image ID (2026-10-14, this host) | `sha256:f629917dc64a85b96370ac53a4fd01fa946679bf2303af8b62f9877c6a5815cd` |
| Production ref format | `192.168.68.109:5000/qertum:<sha>` (CI registry; digest-pinned, never mutable tags) |

Note: the built ID is a function of (source rev, Dockerfile, build context). A rebuild
from the same rev in a different worktree yields a different ID (context `.git`
differs); the source rev remains the contract pin.

## 2. Container shape

- ONE container per tenant: five Qertum services (web frontend, identity, API, ACME,
  queue consumer) + Redis, supervised by supervisord. No per-tenant side containers.
- Entrypoint starts as root only to adopt `/data` ownership, then re-execs as `app`
  (UID 1654). Redis, supervisord and all .NET processes run unprivileged.
- All durable state on the `/data` volume; Redis persistence is non-durable by design
  (CRLs regenerate, ACME nonces are safe to lose).
- The image bakes a Docker HEALTHCHECK and ENTRYPOINT; the SaaS adapter must not
  override the image command.

## 3. Ports and environment

| Service | Container port | Env override |
|---|---|---|
| Web frontend | 8080 | `WEB_PORT` |
| Identity (built-in IdP) | 8081 | `IDENTITY_PORT` |
| API | 8082 | `API_PORT` |
| ACME | 8083 | `ACME_PORT` |

- `QERTUM_HOST` (default `localhost`) is baked into the OIDC authority, redirect URIs,
  and ACME directory URLs at container start. A container that cannot be reached at
  `QERTUM_HOST` has broken browser login/ACME even when all services run.
- The SaaS adapter currently sets only `TENANT_ID`, `CORRELATION_ID`, `PQC_PROFILE`;
  it publishes NO ports and sets no `QERTUM_HOST`/`*_PORT` — see gap G-2.
- Qertum users authenticate through the built-in IdP (port 8081); the SaaS never copies
  SaaS users/sessions/credentials into the container. The one exception is the initial
  `admin` password the buyer will choose when provisioning is implemented (issue #2 decision);
  until then nothing is passed and first login uses the image's well-known bootstrap password
  `password` with forced change (ADR 0004).

## 4. /data layout

- `/data` — all durable state (SQLite databases, CA keys, data-protection keys, audit data).
- `/data/identity` — IdentityService data path (key material + user store); the
  entrypoint adopts image-layer state onto the volume on first start.
- Volume name: `{tenantId}-data` (ADR 0002 derivation), labeled `qertum.tenant-id`.
- Invariant: nothing durable lives outside `/data`.

## 5. Health and readiness

- Docker HEALTHCHECK (baked into the image): `--interval=30s --timeout=10s
  --start-period=60s --retries=5`, running `/usr/local/bin/healthcheck.sh`, which
  reports healthy iff every supervisord-watched process is RUNNING. (The five
  services' own `/health` endpoints are Development-only; the image runs Production.)
- Observed startup on this host (2026-10-14): container healthy ≈10 s after start
  (warm host, image present). The 60 s start-period is a failure-counting grace,
  not a forced delay.
- `DockerRuntime.GetStatusAsync` maps Docker `State.Health.Status == "healthy"` to
  `StatusResult.IsInitialized`; "container running" is never treated as ready.

## 6. Tenant resources (SaaS side, per ADR 0002)

| Resource | Value |
|---|---|
| TenantId | `qtr` + 24 Crockford base32 (server-generated, 120-bit entropy) |
| Container name | `qertum-{tenantId}` |
| Data volume | `{tenantId}-data` |
| Labels | `qertum.tenant-id={id}`, `qertum.correlation-id={id}` on container **and** volume |
| Endpoint (persisted) | `https://{tenantId}.ca.ca.qertum.net` — see gap G-2 |
| PQC profile (persisted) | `ML-KEM-1024 / SLH-DSA-SHA2-128` (from `Provisioning:Qertum:PqcProfile`) |
| ImageDigest (persisted) | `calm-oy/qertum@sha256:<built id>` |

Collision handling (verified in code, `DockerRuntime.CreateAsync`): a container-name
conflict on create resolves by label lookup — same tenant label ⇒ reuse (idempotent
start of the existing container), different tenant label ⇒ `ContainerCollisionException`
(typed; never silent reuse). `CorrelationId` and `FailureInfo` are persisted on
`CaInstance` for reconciliation. Note: `IdempotencyKey` (Task 5 type) is NOT yet
generated/stored by the create flow (column stays NULL); duplicate prevention relies
on the name/label reconciliation above.

## 7. Lifecycle (verified E2E, 2026-10-14)

Full lifecycle in `Provisioning.Mode=Runtime` against the pinned image
(unix socket endpoint, `RetentionMinutes=2`, `SweepIntervalMinutes=1`, fresh DB,
Playwright-driven UI). Tenant `qtreahm2hrkn4vtmr4bw41kak3z`; times relative to
script start (s). DB arithmetic (ticks): `RetainedUntil = DecidedAt + 120.00s`;
`DeletedAt = RetainedUntil + 15.25s`.

| t (s) | Event | Docker state | UI |
|---|---|---|---|
| 1.4 | Customer pays (plan 1) | — | — |
| 1.6 | Instance persisted | container running, health `starting`; volume created | Provisioning |
| ≈10 | First HEALTHCHECK passes | `Up 10 seconds (healthy)` | Provisioning |
| 11.8 | **Active** — via 10 s timer (G-1) | running, healthy | Active |
| 12.0 | Endpoint probe from host | — | `ENOTFOUND` (G-2) |
| 12.1 | Cancellation requested | running, healthy | pending request |
| 14.2 | Admin approves, refund 98.99 USD | — | — |
| ≈15+ | `TerminateAsync`: container stopped+removed; `Retiring`→`Retained` | **container gone; volume kept** | Retained |
| 134.2 | Retention deadline passes | volume still present | Retained |
| 149.4 | Sweeper purges volume; `Retained`→`Deleted`, `DeletedAt` set | **volume gone** | (stays "Retained" — G-5) |

Verified invariants from this run:

- Exactly one container and one volume per tenant; both labeled `qertum.tenant-id`.
- A canceled tenant's CA cannot keep running: the container is gone within seconds of
  approval (observed gone by t≈48 s snapshot; termination is immediate in the flow).
- The data volume is **not** deleted before the deadline (present through t≈139 s)
  and deleted only after it (next sweep tick, 15.25 s past deadline).
- DB converges to `Deleted` + `DeletedAt` with no `FailureInfo` (clean happy path).
- `CaInstance` persists `ProviderResourceId`, `ImageDigest` (digest-pinned ref),
  `CorrelationId`, `ActualProfile`, `RetainedUntil`.

Not exercised by this E2E (need dedicated scenarios): terminate failure → visible
`FailureInfo` + sweeper retry; duplicate create (collision / idempotent reuse);
SaaS restart reconciliation; a functional certificate operation — blocked by G-2.

## 8. Verified gaps (deviations from issue #01 acceptance criteria)

- **G-1** — In Runtime mode `FulfillmentService` promotes Provisioning→Active on a
  10-second timer (`Fulfillment.StatusAt`); no component polls `IQertumRuntime`
  health before Active. Both E2E runs saw Active at t≈10–17 s coinciding with
  ≈10 s container startup — alignment by timing, not verification.
  Acceptance requires Active only after verified health.
- **G-2** — `DockerRuntime.CreateAsync` publishes no ports and sets no
  `QERTUM_HOST`/`*_PORT`; the persisted endpoint (`ca.ca.` double prefix included,
  vs ADR 0002 pattern `https://{id}.ca.<domain>`) is unresolvable from the host
  (`ENOTFOUND`). "Verified endpoint + one agreed certificate operation"
  (acceptance) is therefore untestable; browser login/ACME would be misconfigured.
- **G-3** — `QertumRuntimeService` is a no-op logging wrapper (plan Task 3 intended
  retry orchestration); `SubscriptionService` calls `IQertumRuntime` directly.
- **G-4** — (fixed 2026-10-14) Runtime mode could not boot: `RetentionSweeper`
  (singleton hosted service) consumed scoped `IQertumRuntime` (DockerRuntime);
  DI validation threw at `Build()`. Fixed: DockerRuntime registered as singleton
  (stateless; matches the Fake registration).
- **G-5** — After approval the customer dashboard stops polling (`NeedsPolling`
  requires an Active subscription or a Pending request), so the Retained→Deleted
  transition is never shown (E2E: UI stuck on "Retained" to t=290 s while the DB
  was `Deleted`). Backend state converges correctly.
