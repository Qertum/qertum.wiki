> Documentation for Qertum **1.3.0**. [Latest documentation](/Qertum/qertum/wiki/Home) · [All versions](/Qertum/qertum/wiki/Versions)

# Upgrading

## Before you start

1. **Read the release notes** for the release you are moving to, and open the documentation for that version from [Versions](Versions).
2. **Take a backup and prove it**: [Backup and Restore](/Qertum/qertum/wiki/v1.3.0/Backup-and-Restore). A newer release may migrate the database schema when the API service starts, and an older release cannot be assumed to read a migrated database. Your rollback is the backup.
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

## Changes in 1.3.0 (from 1.2.0)

- No database migration and no setting changes.
- **Automatic renewal waits until at least halfway through a certificate's validity period**, also for certificates
  issued before the upgrade. Only certificates whose configured lead time is longer than half their validity are
  affected; they renew later than before. See [Settings](/Qertum/qertum/wiki/v1.3.0/Web-UI-Settings).
- **Scripts that verify Qertum releases need new cosign options** and the file `signing/trusted_root.json`, because
  signatures are no longer recorded in the public transparency log. See [Verify a Release](/Qertum/qertum/wiki/v1.3.0/Verify-a-Release).

## Changes in 1.1.0 (from 1.0.0)

- The images run on **.NET 11** (1.0.0 ran on .NET 10). Nothing changes in how you start or configure them,
  and 1.1.0 adds no database migration for this. On an x86-64 host the processor must support the
  **x86-64-v2** feature level (processors from about 2009 on); arm64 hosts are not affected.
- Base64 and base64url input must be canonical: the unused bits at the end of the text must be zero, as every
  standard encoder writes them. This applies to ACME requests (JWS parts, CSR) and EST request bodies. A
  client that sends other bits gets the same error as for any text that is not base64.
- A source build needs the **.NET 11 SDK**.
- **Webhooks become notification subscriptions.** On first start the API migrates the database: every webhook
  becomes a subscription with the same id, name, family, events and encrypted secret and one webhook target,
  and pending deliveries carry on. Receivers see no change. `/v1/webhooks` and `qca webhooks` keep working
  (deprecated until 2.0). Email notifications stay off until you set `Notifications__Email__Smtp__Host` and
  the related variables on the API and the queue consumer ([Configuration Reference](/Qertum/qertum/wiki/v1.3.0/Configuration-Reference#notifications)).
  To go back to 1.0.0, restore the backup taken before the upgrade: subscriptions with email or several
  targets do not exist in 1.0.0.
- **Old delivery history is pruned.** Five minutes after the queue consumer starts, and daily after that, it
  deletes delivered and failed deliveries older than `Notifications__DeliveryRetentionDays` (90 days); pending
  ones stay. That includes the 1.0 webhook deliveries the upgrade carried over. To keep more history, set a larger
  value (up to 3650) on the queue consumer before upgrading, or keep the backup taken before the upgrade.

## Changes in 1.0.0 (from 1.0.0-rc7)

- ACME and EST automatically approved renewals now honor `AutoRevokeOnRenewal`: the replaced certificate enters
  pending revocation with reason `superseded` when the renewal is approved, as with manual approval. This applies
  to new renewals after upgrading. Review older protocol renewals and revoke superseded certificates manually
  where needed; existing rows are not changed.

- Startup encrypts legacy plaintext CA key files, including per-issuer files, with the existing Data Protection
  key ring. Files are replaced atomically with owner-only Unix permissions. Back up the data volume before upgrading;
  if migration fails, startup stops with the original key intact. Older backups still contain their original key
  material and must remain protected.
- Bulk operations without a stable creator subject become administrator-only. Create a new preview under your
  current identity if you need to resume a legacy operation as a non-administrator.
- ACME renewal classification requires a previously issued certificate for the same name and account. Pending,
  approved, processing and revocation-pending requests do not qualify for the Pilot-stage classical-key exception.
- TPM secret storage passes wrapping keys through process pipes when sealing and unsealing; it no longer writes
  plaintext wrapping keys to temporary files. Existing TPM-sealed blobs remain compatible.
- Multi container: API, ACME, EST and the queue consumer no longer see `/data/identity` and `/data/web`
  (an empty in-memory directory hides them; API and the queue consumer read `identity/audit-logs` only).
  Refresh `deploy/multi-container/` and run `docker compose up -d`: the `data-init` container is now named
  `qertum-data-init`, and the backup and restore wrappers take the volume from it. With the bind override,
  refresh `docker-compose.bind.yml` too. Restoring an older archive works: the restore wrapper re-runs
  `qertum-data-init` first.
- The built-in identity provider registers the web UI's localhost development addresses
  (`localhost:7077`, `localhost:5137`) only in Development. Outside it they are ignored even when an
  existing `clients.json` lists them; packaged deployments get the real address from the image. A
  standalone identity provider whose web UI really runs on one of those addresses must run in Development
  or list a different address.
- The sign-in form refuses usernames over 256 and passwords over 1024 characters.
- The built-in identity provider issues access tokens valid for 10 minutes instead of an hour
  (`IdentityService__AccessTokenLifetimeMinutes`, 1 to 60), so a disabled or deleted user loses API access within
  that time. The web UI and `qca` renew tokens on their own.
- The first save of the CA settings no longer takes a posted PQC stage: it starts at Enforce, and only an
  administrator changes it (Settings, or `PUT /v1/settings/pqc-stage`).
- `qca` replaces terminal control characters in server text with `?` and writes key files without
  following a symbolic link at the output path.
- Multi container: the image reads the cache address from `VALKEY_ADDRESS`. The old name `REDIS_ADDRESS`
  still works, so an existing override needs no change; rename it when convenient. Code and documentation
  now name the cache Valkey throughout; [why Valkey](/Qertum/qertum/wiki/v1.3.0/Architecture#why-valkey-not-redis).

## Notes for specific releases

- **Request and revocation hardening (rc7)**: a request's certificate type can be changed only while it is
  Pending or Rejected. REST create and update accept at most 100 subject alternative names and 65,536
  characters in `propertiesJson`; EST CSRs accept at most 100 DNS names. Full and delta CRL routes now share
  the certificate-request and OCSP rate limit: 100 requests per caller per 60 seconds, with a queue of 10 by
  default. A client that exceeds the configured limit receives HTTP 429. Existing issued certificates do not
  change, and rc7 adds no database migration over rc6.
- **Protocol and access hardening (rc5)**: OCSP now shares the certificate-request rate limit, including anonymous
  requests keyed by client address. Interactive web navigation now enforces every page's declared permissions.
  `clients.json` and one-time API secret files receive the same owner-only Unix handling as `users.json`.
- **EST changes (rc5)**: `qca est credentials create` uses a hidden password prompt or `--password-stdin`; the old
  password arguments are refused. Certificate-based re-enrolment requires an issued EST certificate with explicit
  client authentication and signing usage. Configure a dedicated EST client-authentication template, including DNS
  SANs when needed. The default WebServer template remains server-only; use credentials at `/simpleenroll` again
  for older devices. Certificates from other workflows and certificates pending revocation are refused.
- **ACME network changes (rc5)**: public catch-all CIDRs no longer permit private/loopback targets. Add only the
  specific internal ranges that your clients need; metadata and link-local addresses still cannot be allowed.
- **Valkey replaces Redis (rc5)**: the shared cache is now Valkey (Redis-compatible, BSD-3-Clause; [why](/Qertum/qertum/wiki/v1.3.0/Architecture#why-valkey-not-redis)). Single container:
  nothing to do. Multi container: the new compose file pulls `valkey/valkey` for the `cache` service; `docker compose up -d`
  replaces the old Redis container. The cache holds only regenerable data, so nothing is migrated.
- **Deployment isolation and local HTTP defaults (rc5)**: recreate containers after reviewing the new compose files.
  Browser/API ports bind to `127.0.0.1`; use a TLS proxy for remote access or SSH tunnels for a local trial.
  Multi-container web/identity mount only their own subdirectories. Keep the existing named volume and project,
  or add `docker-compose.bind.yml` with the existing absolute `QERTUM_DATA` path for bind installs.
  No data moves or gets deleted; backup/restore keeps the same `/data` layout. Named subpaths need Docker 26+
  and Compose 2.35+; the bind override needs Compose 2.24.4+. Existing web sessions need a fresh sign-in once.
  Multi-container HTTP now fails unless `QERTUM_ALLOW_INSECURE_HTTP=true`; that lab opt-in also needs a bind
  address reachable by containers. Prefer the complete [TLS proxy setup](/Qertum/qertum/wiki/v1.3.0/TLS-and-Reverse-Proxy#multi-container).

- **1.0.0-rc5**: the built-in identity provider creates `users.json` readable and writable by its owner only
  (Unix mode 0600), including temporary files. Starting the identity service also repairs permissions on an existing
  `users.json` without changing users or passwords. Run it as the owner of its data files. Windows continues to use
  inherited data-directory ACLs. Copies and backups taken before this release retain their old permissions.
- **1.0.0-rc4.3**: tighter rules found by code scanning of the rc4.2 source. Two database migrations (new columns,
  applied at start; existing policies keep issuing as before).
  - Multi container with `QERTUM_SCHEME=https`: the identity service now refuses plain HTTP that reaches its port
    directly. Through the TLS proxy nothing changes. To keep the old behaviour set
    `IdentityService__DisableTransportSecurity=true`.
  - A certificate issued from a template that can sign certificates (for example **SubordinateCA**) now has a path
    length of 0: it signs end-entity certificates only. Use the issuer ceremony (`qca issuers create-intermediate`)
    for a CA that issues further CAs. Certificates issued before are unchanged.
  - Renewing the root through the shared renew route now needs a second person to approve, like a subordinate CA,
    unless an administrator has waived that rule. Whoever filed a renewal of a CA certificate cannot approve it.
  - Requests must give email and UPN entries as `local@domain`. Policies can now restrict both (allowed email
    domains, allowed UPN suffixes); link the **ClientAuth** template to such a policy if you issue UPNs.
  - Sign-in also stops after 100 failed attempts from one client address within 15 minutes, across all user names.
  - `/connect/logout` without the signed-in user's own `id_token_hint` shows a confirmation page instead of signing
    out at once. The Qertum web UI sends the hint; another application that links to `/connect/logout` without one
    gets the page.
  - `qca root sign` refuses a request named `root` or `chain` and never overwrites an earlier certificate file.
- **1.0.0-rc4.2**: tighter rules found by code scanning of the rc4.1 source. No migration.
  - `PUT /v1/certificate-requests/{id}` no longer changes a request's status; a `status` in the body is ignored.
    Approve, reject and revoke have their own routes.
  - Revoking a CA certificate (a subordinate CA or the root) and renewing the root need `certificates.ca` as well as
    the usual permission. Bulk revoke and bulk renew leave CA certificates out, and automatic renewal never renews
    the root.
  - ACME account keys must be RSA keys of at least 2048 bits (or an EC key), like the keys in certificate requests;
    a client registered with a weaker RSA account key must register a new account.
  - Sign-in counts failed attempts per user name and client address, so wrong passwords typed elsewhere no longer
    lock you out; a looser per-user limit across all addresses remains.
  - Signing out of the web UI is a form post; a bookmark or link to `/signout` no longer works.
- **1.0.0-rc4.1**: backup archives are now written readable by their owner only (mode 0600). Archives taken with
  earlier releases are readable by every local user of the machine that holds them: run `chmod 600` on them once.
  No migration and no configuration change.
- **1.0.0-rc4**: the encryption key ring in `/data/DataProtection-Keys` (which protects the CA key, stored private keys
  and webhook secrets) was written **unencrypted** by every earlier release, whatever secret storage was chosen: the
  local file key or the TPM was never applied to it. The first start of rc4 encrypts the key ring files (the API log
  says how many). Backups taken before rc4 still hold the key ring in plain text, so anyone with such a backup can
  decrypt the CA key without the file key or the TPM: keep them as safe as the CA key itself, or replace them with a
  new backup and delete the old ones. If you enabled TPM storage on an earlier release, nothing was lost: the key
  ring was readable without the TPM; it is sealed to the TPM from rc4 on.
- **1.0.0-rc4, breaking change**: behind a TLS proxy (`QERTUM_PUBLIC_SCHEME=https`, or `QERTUM_SCHEME=https` for
  multi container) also set `QERTUM_TRUSTED_PROXIES` to the proxy's IP address or network (for example its Docker
  network's subnet). Without it the container, or the web, identity and API containers, stop at start (exit 64).
  The services now accept `X-Forwarded-Proto` and `X-Forwarded-For` only from those addresses; before, any client
  that reached their ports directly could claim https or another address. Plain http deployments change nothing.
- **1.0.0-rc4, breaking change**: an access token from the built-in identity provider carries the API audience
  (`qertum-api`) only when the client asked for the `qertum-api` scope. Before, every token carried it, so a client
  that requested only `openid profile` could still call the API with the user's roles. A client that calls the API
  without requesting the scope now gets **401 Unauthorized**: add `scope=qertum-api` to its token request (with
  `client_credentials`, also `-d scope=qertum-api` in curl) and check that its `clients.json` entry permits that scope.
  The web UI, `qca` and the automation snippets already request it. Tokens issued before the upgrade stay valid until
  they expire (about an hour); refresh tokens issued without the scope keep returning tokens without the audience,
  so sign in again. Another OpenID Connect provider is not affected: its audience comes from its own settings.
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
  see [Issuer Compromise Recovery](/Qertum/qertum/wiki/v1.3.0/Issuer-Compromise-Recovery). Choose *Retire* in Settings if you want only the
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
- Webhook destination rules became stricter in some releases: private addresses are blocked unless an administrator adds an exact rule. If webhooks to an internal receiver stop after an upgrade, add the rule (Webhook tab of the Notifications page, or `qca webhooks destinations add`).
