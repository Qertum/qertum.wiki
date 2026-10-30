> Documentation for the image tag **1.0.0-rc2**. See [Versions](Versions) for the documentation of a release.

# Upgrading

## Before you start

1. **Read the release notes** for the release you are moving to, and open the documentation for that version from [Versions](Versions).
2. **Take a backup and prove it**: [Backup and Restore](Backup-and-Restore). A newer release may migrate the database schema when the API service starts, and an older release cannot be assumed to read a migrated database. Your rollback is the backup.
3. Note your current image tag, so you can go back to it.

## Single container

```bash
docker pull qertum/qertum:<new-tag>
docker stop qertum && docker rm qertum
# run again with the same -e, -p and -v options and the new tag
```

The data lives on the `/data` volume, so removing the container keeps it. Use the **same** `QERTUM_HOST`, ports and volume as before.

With Compose, change the tag in the compose file and run `docker compose pull && docker compose up -d`.

## Multi container

```bash
# update QERTUM_IMAGE in .env, then
docker compose -f deploy/multi-container/docker-compose.yml \
  --env-file deploy/multi-container/.env pull
docker compose -f deploy/multi-container/docker-compose.yml \
  --env-file deploy/multi-container/.env up -d
```

Also refresh your copy of the `deploy/multi-container/` folder from the same release, so the compose file matches the image.

## Notes for specific releases

- **1.0.0-rc2**: the first start applies two migrations: issuer names are no longer unique (a renewed CA keeps its
  name) and each issuer records which issuer it renews. Certificates, CAs, the CRL, sign-in and the audit log carry
  over unchanged, and the audit hash chains continue. Set `QERTUM_HOST` to the public address exactly as users type
  it; behind a TLS proxy also set `QERTUM_PUBLIC_SCHEME=https` (single container) or `QERTUM_SCHEME=https` (multi
  container), which sign-in behind a proxy now needs. The web UI has a new look, so pictures in older guides differ.
- **1.0.0-rc1.1**: the first start applies one migration. It adds the setting *When a CA certificate is revoked*
  (Settings, Issuance) with the value *HardStop*, and a column that records when an issuer was taken out of service.
  Nothing changes until a CA certificate is revoked. From then on a revoked root or intermediate stops issuing at once;
  see [Issuer Compromise Recovery](Issuer-Compromise-Recovery). Choose *Retire* in Settings if you want only the
  revoked issuer retired. A request body the API cannot read now answers 400 instead of 500.

## Check afterwards

- `docker ps` shows every container `healthy`.
- You can sign in, and Settings, System shows the CA initialised.
- `qca doctor` reports no failures.

## Roll back

1. Stop the stack.
2. Run the previous image tag.
3. If the new release already changed the database, restore the backup you took before upgrading. Do not point an older image at a newer database.

## Notes

- The identity service rotates its own signing certificates at start-up when the newest is within `IdentityService__CertificateRenewBeforeDays` (default 90) of expiry. A container that never restarts never rotates, so restart at least once inside that window. Normal upgrades cover it.
- Webhook destination rules became stricter in some releases: private addresses are blocked unless an administrator adds an exact rule. If webhooks to an internal receiver stop after an upgrade, add the rule (Webhooks page, or `qca webhooks destinations add`).
