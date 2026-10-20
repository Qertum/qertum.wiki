# Trust boundaries

Owner: #12 (table and invariants) · updated per issue as boundaries are wired.

## Current state

Single local process (static server-rendered Razor + SQLite). Login is local ASP.NET Core
Identity; there is no payment provider and no tenant plane wired to signup yet, so
orders are recorded as requests only.

## Target framework

| # | Boundary | Notes |
|---|----------|-------|
| B1 | user ↔ SaaS web (static server-rendered pages) | local Identity cookie login (#02) |
| B2 | SaaS control plane ↔ Qertum tenant plane | one-time bootstrap secret channel at container creation; tenant→SaaS carries only observed state / health / verification results; SaaS holds tenant **metadata** only (endpoint, status, digest, correlation); the tenant plane has its own IdP and users |
| B3 | SaaS ↔ Azure (#07) | deployments via CI/service principal; secrets by reference |
| B4 | SaaS ↔ VM agent (#08) | agent messages validated against the event envelope; agent credentials are class 6 secrets |
| B5 | SaaS ↔ payment provider (#04) | signed webhooks; provider event-ID dedup |
| B6 | SaaS ↔ IdP (#02) | OIDC; secure cookies |
| B7 | Qertum tenant plane ↔ its own clients (ACME/EST/REST) | entirely outside the SaaS |

## Stable invariants

- Single direction of trust per boundary.
- No standing shared secret between the control plane and a tenant plane beyond the
  one-time bootstrap channel.

## Change rule

#12 owns this table; each wiring issue (#01–#09) updates its row when it lands the
integration. Any change to a stable invariant requires an ADR.
