# Deployment

Owner: #05

## Current state

`dotnet run`; `EnsureCreated()` + idempotent seed at startup; no release artifact exists.

## Target framework

- Pinned-input release artifact (source revision + dependency set fixed).
- Gitea-compatible CI: restore / build / test / artifact.
- Deploy only passing artifacts.
- Staging → production boundaries.
- Blazor interactive-server behavior across scaling/rolling releases (shared
  data-protection keys).

## Stop conditions

- Never deploy a failing artifact.
- Never to production without the explicit approval gate.

## Change rule

#05 confirms the deployment pipeline; any weakening of a stop condition requires an ADR.
