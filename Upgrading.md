> Documentation for the image tag **1.0.0-rc3**. See [Versions](Versions) for the documentation of a release.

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

- **1.0.0-rc3**: a certificate template's key usages, extended key usages, name types and custom extensions are checked
  when the template is saved, and again when a certificate is issued from it. A template saved earlier through the
  REST API or `qca` with a value that cannot be read (broken JSON, a misspelt key usage, an OID not in dotted form)
  used to issue certificates without that extension; its requests are now rejected, and the rejection reason names
  the template and the field. Open the template, correct the field and save it, then submit the request again.
  Templates edited only in the web UI are not affected.
- **1.0.0-rc3**: the private key of the second certificate of a paired request (hybrid or signing + encryption) used to
  be stored unencrypted in the database. The first start encrypts every such key, like the other private keys.
  Backups taken before 1.0.0-rc3 still hold those keys in plain text: keep them as safe as the keys themselves, or
  replace them with a new backup and delete the old ones.
- **1.0.0-rc3**: requests and templates can no longer use the type `RootCA`; the root CA is set up in onboarding only. A
  template with that type key (only possible through the REST API or `qca`) no longer accepts requests: create one
  under another type key. ACME and EST refuse CSRs whose RSA key is shorter than 2048 bits or whose public exponent
  is below 65537. Webhook listings no longer return the signing secret (they say whether one is set). An unexpected
  server error answers with a fixed message and the correlation id instead of the internal error text.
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
