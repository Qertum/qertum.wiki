# Rollback

Owner: #05

## Current state

Only the documented dev-DB reset: delete the gitignored `data/qertum.db` and restart.

## Target framework

- Revert to the previous passing artifact.
- Migration-safe ordering: migrations backward-compatible, or paired with rollback plans
  (per #03).
- **Tenant image rollback by pinned sha tag** — the Qertum product's own
  `QERTUM_IMAGE_TAG=<sha>` procedure, verified and cited.

## Stop conditions

- No rollback across a breaking schema boundary without backup-restore.
- Never "roll back" payment state — that is provider reconciliation (#04).

## Change rule

#05 confirms artifact rollback; #03 owns migration ordering. Any weakening of a stop
condition requires an ADR.
