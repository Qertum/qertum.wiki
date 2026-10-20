# Restore

Owner: #05 · tenant side references #09

## Current state

Dev DB disposable; no backups.

## Target framework

- SaaS DB backup/restore with retention and restore objectives (#03).
- **Tenant `/data` restore via the product's own `backup.sh` / `restore.sh`** (verified:
  consistent snapshot via brief stop, `--volumes-from`, restore onto a fresh container;
  TPM-backed storage restores only to the same TPM — documented caveat).

## Stop conditions

- Confirm scope (SaaS DB vs tenant `/data`) before any restore.
- Never restore tenant data onto another tenant's disk.

## Change rule

#03 confirms SaaS backup/restore objectives; #09 owns the tenant-side retention details.
Any weakening of a stop condition requires an ADR.
