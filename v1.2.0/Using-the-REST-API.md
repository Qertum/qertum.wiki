> Documentation for Qertum **1.2.0**. [Latest documentation](/Qertum/qertum/wiki/Home) · [All versions](/Qertum/qertum/wiki/Versions)

# Using the REST API

An authenticated caller can read the server version, source revision and current release notes using `GET /v1/server-version`. Development builds report `dev` and may have no notes. Its `update` object reports the optional update check: `state` (`Disabled`, `Development`, `Unreachable`, `UpToDate` or `UpdateAvailable`), `latestVersion`, `releaseUrl`, `lastSuccessUtc`, `lastAttemptUtc` and `lastError`.

Everything the web UI and `qca` do goes through the REST API of the `apiservice`, by default on port 8082. All routes are under `/v1`, for example `http://<QERTUM_HOST>:8082/v1/certificate-requests`. Requests and responses are JSON.

The interactive OpenAPI page is only available on development builds, so this page is the reference for a deployed system.

## Getting a token

The API accepts a bearer token (a JWT) issued by your identity provider and validated locally against its published keys. Qertum does not issue API tokens itself.

| Caller | How it gets a token |
|---|---|
| A person | Signs in through the web UI, or uses `qca auth login` (device authorization flow) |
| A script or another system | The OAuth **client credentials** grant with a client defined in your identity provider |

With the built-in identity provider, the token endpoint is `http://<QERTUM_HOST>:8081/connect/token`. Request the `qertum-api` scope: only a token issued with it carries the audience the API accepts, and one without it is refused with 401. An automation client is an entry in its `clients.json` with the `client_credentials` grant and the roles its tokens should carry; edit the file on the identity volume and restart the identity service. With another OpenID Connect provider, create a client there. Details and per-provider notes are in the identity provider documentation shipped with the release.

```bash
TOKEN=$(curl -s -u "$CLIENT_ID:$CLIENT_SECRET" \
  -d grant_type=client_credentials -d scope=qertum-api \
  http://qertum.example.org:8081/connect/token | jq -r .access_token)

curl -s -H "Authorization: Bearer $TOKEN" http://qertum.example.org:8082/v1/me/access
```

Keep token lifetimes short. A token that was revoked stays valid until it expires. A machine token carries no interactive sign-in, so it is refused for operations that require step-up authentication unless your identity provider stamps the required claims.

## Conventions

- **Authorization.** Each route needs a permission (see [Using the Web UI](/Qertum/qertum/wiki/v1.2.0/Using-the-Web-UI#signing-in)). Without it you get `403`; without a valid token, `401`.
- **Errors** are `application/problem+json`: `title` is the category, `detail` the reason, `traceId` the correlation id. The same id is in the `X-Correlation-Id` response header on every response, so quote it when you report a problem.
- **Paging.** List routes take `page` (from 1) and `pageSize`, and return `{ items, totalCount, page, ... }`.
- **Rate limit.** Routes under `/v1/certificate-requests` are limited per caller (100 requests per 60 seconds by default); excess requests get `429`.
- **Asynchronous work.** Approving and revoking return immediately; issuance and revocation finish in the background. While a request is in progress, responses carry `Retry-After: 2`; poll `GET /v1/certificate-requests/{id}` until the status is final (`Issued`, `Rejected` or `Revoked`).
- **Private keys** are never part of a response body. Only the two key download routes below return a key, and each is audited.
- **IDs** are GUIDs.

## Request, approve, download

```bash
API=http://qertum.example.org:8082/v1
H="Authorization: Bearer $TOKEN"

# 1. file a request: it is created Pending
ID=$(curl -s -H "$H" -H 'Content-Type: application/json' -d '{
  "commonName": "www.example.com",
  "type": "WebServer",
  "keyAlgorithm": "ECDSA-P256",
  "validityDays": 90,
  "propertiesJson": "{\"dnsNames\":[\"www.example.com\"]}"
}' $API/certificate-requests | jq -r .id)

# propertiesJson: at most 100 subject alternative names in all (DNS, IP, email, UPN) and 64 KiB; more is a 400.

# 2. approve it (needs certificates.manage)
curl -s -X POST -H "$H" $API/certificate-requests/$ID/approve

# 3. wait until issued
until [ "$(curl -s -H "$H" $API/certificate-requests/$ID | jq -r .status)" = Issued ]; do sleep 2; done

# 4. download the certificate
curl -s -H "$H" "$API/certificate-requests/$ID/certificate?format=pem" -o www.example.com.pem

# revoke later
curl -s -X POST -H "$H" -H 'Content-Type: application/json' -d '{"reason":"key compromise"}' \
  $API/certificate-requests/$ID/revoke
```

To ask whether policy would accept a request without creating it, `POST /v1/certificate-requests/preview` takes the same body. The requester is always taken from your token; any name in the body is ignored.

## Routes

`P:` shows the permission needed. "Signed in" means any valid token; "admin" means the `admin` role.

### Certificates

| Route | P: | Purpose |
|---|---|---|
| `GET /v1/certificate-requests` | view | List requests (paged); a request not yet issued carries `effectiveValidityDays` |
| `GET /v1/certificate-requests/status-counts` | view | Counts by status |
| `GET /v1/certificate-requests/summary` | view | Summary figures |
| `GET /v1/certificate-requests/issued` | view | Issued certificates; `validOnly=true` leaves out expired, revoked and revoking ones and those under a revoked or expired CA |
| `GET /v1/certificate-requests/issued/validity-counts` | view | Issued, grouped by remaining validity; takes `validOnly=true` too |
| `GET /v1/certificate-requests/rejected` | view | Rejected requests |
| `GET /v1/certificate-requests/revoked` | view | Revoked certificates |
| `GET /v1/certificate-requests/expired` | view | Expired certificates |
| `GET /v1/certificate-requests/{id}` | view | One request. `validityDays` is what it asked for (null = the default); until it is issued, `effectiveValidityDays` is the validity it will get (its own value, else the template default, else the CA default; for a root CA request, the validity chosen at onboarding) |
| `GET /v1/certificate-requests/{id}/timeline` | view | Lifecycle history |
| `POST /v1/certificate-requests` | create | File a request (starts Pending) |
| `POST /v1/certificate-requests/preview` | create | Check a request against policy |
| `PUT /v1/certificate-requests/{id}` | manage | Edit a request's fields; changing its type requires Pending or Rejected, otherwise 409. Status changes only through approve, reject and revoke |
| `DELETE /v1/certificate-requests/{id}` | manage | Delete a request |
| `POST /v1/certificate-requests/{id}/approve` | manage | Approve |
| `GET /v1/certificate-requests/{id}/approval-preview` | manage | Would approval pass policy |
| `POST /v1/certificate-requests/{id}/reject` | manage | Reject |
| `POST /v1/certificate-requests/{id}/revoke` | manage (a CA certificate: also `certificates.ca`) | Revoke, body `{ "reason": ... }` |
| `POST /v1/certificate-requests/{id}/renew` | create (the root: also `certificates.ca`) | Renew |
| `PUT /v1/certificate-requests/{id}/metadata` | owner or manage | Set owner team, contact, purpose and so on |
| `GET /v1/certificate-requests/{id}/observations` | view | Where the certificate was seen, newest first: `source` (`AcmeValidation`, `EstPeer`, `Retrieved`, `Probe`, `Acknowledgement`), `address`, `identifier`, `firstSeenUtc`, `lastSeenUtc`, `reported` (true only for an acknowledgement: the target's own claim, not an observation), `site` (`{id, name}` of the site whose range holds the address, or null: unlocated), `location` (`{source, name, countryCode, city, latitude, longitude}`: `source` `Site` when a site holds the address, else `Geolocation` from the embedded database for a public address; null when neither places it) |
| `POST /v1/certificate-requests/{id}/acknowledgements` | deployments.report + owner or admin | Report the certificate installed: `{"fingerprint": "<sha256 hex of the leaf>", "name": "www.example.com", "address": "192.0.2.10"}`. 204 recorded (a repeat moves its last-seen time), 409 not issued, 422 when the fingerprint is not this certificate's (or its PQC certificate's) or the name is not one of its names (a wildcard name covers one label) |
| `GET /v1/certificate-requests/{id}/probes` | view | Endpoint probe report: whether the certificate is probed (and why not), never-probe, names not probed, and per name, address and port the `state` (`Current`, `Stale`, `Other`, `Unreachable`, `NotAllowed`), served fingerprint, chain match and times |
| `GET /v1/certificate-requests/{id}/probes/history?page=` | view | How the probe results changed, newest first, 100 per page |
| `PUT /v1/certificate-requests/{id}/probe-exclusion` | view + requester or manage | Never probe this certificate (`{"excluded": true}`); kept by renewals |
| `POST /v1/certificate-requests/{id}/probe` | view + requester or manage | Probe now: 202 queued (or already queued), 409 when probing is off, 422 with the reason when the certificate is not probed |
| `GET /v1/certificate-requests/{id}/certificate` | view | Download certificate, `format=pem|crt|cer|p7b`, `pqc=true` for the second certificate, `chain=true` appends the CA certificate (pem, crt, p7b); each download is recorded as a retrieval (see observations) |
| `GET /v1/certificate-requests/{id}/private-key` | owner or admin | Download the key (audited, may need step-up), `pqc=true` for the second key of a pair |
| `POST /v1/certificate-requests/{id}/pfx` | owner or admin | Download a password-protected PFX (audited, may need step-up) |
| `POST /v1/certificate-requests/{id}/notes` | view | Add a note |
| `PUT /v1/certificate-requests/{id}/notes/{noteId}` | author | Edit a note |
| `DELETE /v1/certificate-requests/{id}/notes/{noteId}` | author | Delete a note |
| `GET /v1/certificate-inventory` | view | Every issued certificate with its real key, signature, chain status and expiry |
| `GET /v1/notices` | view | Expiry and stalled-renewal notices |
| `GET /v1/pqc/migration-report` | view | Post-quantum migration report |
| `GET /v1/dashboard/attention` | signed in | What needs attention |
| `GET /v1/me/access` | signed in | Your roles and permissions |
| `GET /v1/enrollment/options` | create | Enrollment options |

### Templates and policies

| Route | P: | Purpose |
|---|---|---|
| `GET /v1/certificate-templates` | view | List templates |
| `GET /v1/certificate-templates/{id}` | view | One template |
| `POST /v1/certificate-templates` | settings | Create |
| `PUT /v1/certificate-templates/{id}` | settings | Update |
| `DELETE /v1/certificate-templates/{id}` | settings | Delete |
| `PUT /v1/certificate-templates/{id}/issuance-policy` | policies.publish | Link a policy |
| `PUT /v1/certificate-templates/{id}/issuer` | settings | Choose the issuer |
| `PUT /v1/certificate-templates/{id}/pqc-stage` | admin | Set the post-quantum stage for one template |
| `GET /v1/issuance-policies` | view | List policies |
| `GET /v1/issuance-policies/{id}` | view | One policy |
| `GET /v1/issuance-policies/{id}/versions` | view | Versions |
| `POST /v1/issuance-policies` | settings | Create |
| `PUT /v1/issuance-policies/{id}` | settings | Rename |
| `PUT /v1/issuance-policies/{id}/draft` | settings | Replace the draft rules |
| `DELETE /v1/issuance-policies/{id}/draft` | settings | Discard the draft |
| `POST /v1/issuance-policies/{id}/publish` | policies.publish | Enforce the draft |
| `POST /v1/issuance-policies/{id}/archive` | settings | Archive |
| `POST /v1/issuance-policies/{id}/unarchive` | settings | Unarchive |
| `DELETE /v1/issuance-policies/{id}` | settings | Delete |
| `GET /v1/pqc-exceptions` | admin | List exceptions |
| `POST /v1/pqc-exceptions` | admin | Grant an exception |
| `POST /v1/pqc-exceptions/{id}/revoke` | admin | End an exception |

A template's `keyUsagesJson`, `extendedKeyUsagesJson` and `sanTypesJson` are JSON arrays of strings, and `customExtensionsJson` is null or an array of `{"oid", "value", "critical"}`. Create and update answer 400 with the field and the reason when one is not: key usages are `DigitalSignature`, `NonRepudiation`, `KeyEncipherment`, `KeyAgreement`, `DataEncipherment`, `KeyCertSign`, `CrlSign`, `EncipherOnly`, `DecipherOnly` (exact spelling), name types `dns`, `ip`, `email`, `upn`, OIDs in dotted form, nothing listed twice, and no custom extension under `2.5.29.*` (the standard X.509 extensions, which Qertum sets itself).

### CA and issuers

| Route | P: | Purpose |
|---|---|---|
| `GET /v1/ca/status` | signed in | CA state |
| `GET /v1/ca/certificate` | signed in | The CA certificate |
| `POST /v1/ca/generate` | settings | Generate a root CA |
| `POST /v1/ca/import` | settings | Import a CA |
| `GET /v1/issuers` | view | List issuers; `validOnly=true` leaves out revoked, expired, archived and destroyed ones and those under a revoked or expired CA |
| `GET /v1/issuers/{id}` | view | One issuer |
| `POST /v1/issuers/{id}/renew` | admin | Renew an intermediate with a new key under the same name; finishes at once when Qertum holds the parent's key, else returns a request file for the parent to sign |
| `GET /v1/issuers/{id}/certificate` | none | Issuer certificate, `format=der` for DER |
| `GET /v1/issuers/{id}/chain` | none | Chain to the root |
| `GET /v1/issuers/trust-bundle` | none | Roots of every active or retired issuer |
| `POST /v1/issuers/intermediates` | admin | Create an intermediate |
| `GET /v1/issuers/{id}/request` | admin | Request file of a pending intermediate |
| `POST /v1/issuers/{id}/certificate` | admin | Install the signed certificate |
| `POST /v1/issuers/{id}/crl` | admin | Upload an offline issuer's CRL |
| `POST /v1/issuers/{id}/make-default` | admin | Make the default issuer |
| `POST /v1/issuers/{id}/retire` | admin | Stop signing |
| `POST /v1/issuers/{id}/archive` | admin | Archive |
| `DELETE /v1/issuers/{id}` | admin | Abandon a pending intermediate |
| `GET /v1/issuers/{id}/private-key` | admin | Export the CA key (audited, step-up) |
| `POST /v1/issuers/{id}/pfx` | admin | Export a CA PFX (audited, step-up) |
| `POST /v1/crl/reset-base` | settings | Reset the CRL base |

### Operations and administration

| Route | P: | Purpose |
|---|---|---|
| `GET /v1/sites`, `GET /v1/sites/{id}` | view | Sites: name, `latitude`, `longitude`, `ranges` (canonical CIDR) |
| `GET /v1/deployment-map` | view | Where issued, unexpired certificates are deployed: `points` (one per site or geolocated city: `location`, `certificateCount`, `state` = worst of `Stale`, `Unreachable`, `Current`, `Observed`, the four per-state counts, and up to 100 `certificates` {`id`, `commonName`, `state`}), `unlocatedCertificates`, `geolocation` (attribution). Filters `issuerId`, `template`, `ownerTeam`, `state` (400 for an unknown state) |
| `GET /v1/geolocation` | view | The embedded IP geolocation database: `available`, `source`, `databaseBuildDateUtc`, `attribution` and `licenseUrl` (show the attribution wherever locations are displayed: CC BY 4.0) |
| `POST /v1/sites`, `PUT /v1/sites/{id}`, `DELETE /v1/sites/{id}` | admin | Create, replace or delete a site (`{"name": "HQ", "latitude": 60.17, "longitude": 24.94, "ranges": ["10.0.0.0/8"]}`); 409 when another site has the name (ignoring case) or one of the ranges. An observed address in a site's range is placed there, the most specific prefix winning; the observations list shows it as `site` |
| `POST /v1/data-subjects/export` | admin | Every value the CA database holds for one person (`{"name", "subject", "email", "address"}`, at least one, exact match): `records` (`store`, `recordId`, `field`, `value`, `context`, `atUtc`, `erasable`, `keptReason`), `truncated` (more than 5000), `notCovered`. Step-up; audited with the fields and count only |
| `POST /v1/data-subjects/erasures` | admin | Create a pending erasure for the same query: 201 `{id, preview}`. Nothing is erased yet |
| `GET /v1/data-subjects/erasures/{id}` | admin | Status (`Pending`, `Executed`, `Expired`), who and when, counts; never the query |
| `POST /v1/data-subjects/erasures/{id}/execute` | admin | Erase, once, within 24 hours: `{id, erased: {store: count}, keptCount}`; 409 when executed or expired. Step-up and two-person approval (`data-subject-erase`) |
| `POST /v1/bulk-operations/preview` | by kind | Preview a bulk revoke or renew |
| `POST /v1/bulk-operations/{id}/execute` | by kind | Run a previewed operation |
| `POST /v1/bulk-operations/{id}/cancel` | by kind | Cancel a preview |
| `GET /v1/bulk-operations` | signed in | List bulk operations |
| `GET /v1/bulk-operations/{id}` | signed in | One operation |
| `GET /v1/bulk-operations/{id}/items` | signed in | Its items |
| `GET /v1/settings` | settings | CA settings |
| `PUT /v1/settings` | settings | Change settings |
| `PUT /v1/settings/pqc-stage` | admin | Post-quantum enforcement stage |
| `PUT /v1/settings/ca-approval` | admin | Who approves CA-capable requests |
| `PUT /v1/settings/revoked-issuer` | admin | HardStop or Retire: what revoking an issuer's own certificate does |
| `PUT /v1/settings/issuer-strength` | admin | Off, Warn or Enforce: a key may not claim a higher post-quantum level than its issuer |
| `PUT /v1/settings/two-person-approval` | admin | Switch two-person approval |
| `PUT /v1/settings/update-check` | admin | Switch the check for newer releases (`{"enabled": true}`) |
| `PUT /v1/settings/est-peer-recording` | admin | Switch recording of the EST enrolling device's IP address (`{"enabled": false}`); on by default |
| `GET /v1/settings/probe` | settings | Endpoint probe settings |
| `PUT /v1/settings/probe` | admin | Replace the endpoint probe settings (`{"enabled": true, "allowedNetworks": ["10.0.0.0/8"], "allowedNames": [".corp.example"], "ports": [443]}`); off by default, step-up when enabled |
| `POST /v1/approvals` | signed in | Ask a second administrator to approve |
| `POST /v1/approvals/{id}/approve` | signed in | Approve (a different administrator than the requester) |
| `POST /v1/approvals/{id}/deny` | signed in | Deny (an administrator) |
| `GET /v1/approvals` | signed in | List approvals |
| `GET /v1/permissions` | admin | Role permissions |
| `PUT /v1/permissions/{role}` | admin | Replace a role's permissions |
| `GET /v1/notifications/subscriptions?channel=` | settings | List subscriptions with their targets (a signing secret is never returned, only `hasSecret`) |
| `GET /v1/notifications/subscriptions/{id}` | settings | One subscription |
| `POST /v1/notifications/subscriptions` | settings | Create, with or without `targets`; each target names its `channel` (`Webhook`, `Email`) |
| `PUT /v1/notifications/subscriptions/{id}` | settings | Change the fields; without `targets` the targets stay (and must fit the new family), with `targets` the whole set is replaced (matched by `id`; missing ones removed; webhook `secret` null keeps, `""` clears) |
| `POST /v1/notifications/subscriptions/{id}/targets` | settings | Add one target (at most 10 per subscription) |
| `PUT /v1/notifications/subscriptions/{id}/targets/{targetId}` | settings | Change one target (its `channel` cannot change) |
| `DELETE /v1/notifications/subscriptions/{id}/targets/{targetId}` | settings | Remove one target and its pending deliveries |
| `DELETE /v1/notifications/subscriptions/{id}` | settings | Delete with targets and pending deliveries |
| `POST /v1/notifications/subscriptions/{id}/test` | settings | Send a test event to every enabled target, or `{"targetId": …}` |
| `GET /v1/notifications/deliveries?subscriptionId=&channel=&skip=&take=` | settings | Delivery history (no payload, URL or recipients) |
| `GET /v1/notifications/channels` | settings | Which channels this server can use |
| `GET/POST/PUT/DELETE /v1/webhooks` | settings | The 1.0 webhook routes, deprecated until 2.0 (`Deprecation` header): subscriptions with exactly one webhook target; editing any other answers `409` |
| `GET /v1/webhook-destinations` | admin | Allowed destinations |
| `GET /v1/acme/orders` | settings | ACME orders |
| `GET /v1/acme/external-account-keys` | settings | ACME external account bindings |
| `POST /v1/acme/external-account-keys` | settings | Create one (the key is shown once) |
| `GET /v1/est/enrollment-credentials` | settings | EST credentials |
| `POST /v1/est/enrollment-credentials` | settings | Create one (the password is shown once) |
| `GET /v1/audit-log` | admin | Audit log, newest first |
| `GET /v1/audit-log/checkpoint` | admin | Head of each audit hash chain |

Some groups have more routes than listed here (editing and deleting ACME and EST credentials, webhook destination rules, bulk operation details). The `qca <group> --help` output of the release you run lists the matching commands, and each calls exactly one of these routes.

## Certificate revocation and status

If callers revoke the same issued certificate concurrently, only one request is accepted. Its revocation reason is retained through background processing, CRL and OCSP publication; competing requests cannot replace it or queue another revocation.

The CRL and OCSP responder follow their own protocol formats rather than the JSON conventions above. Point relying parties at `/v1/crl` and `/v1/ocsp` on the API port, or at the CRL and OCSP URLs embedded in the certificates themselves. ACME is served under `/acme/` on its own port and EST under `/.well-known/est/`; see [Architecture](/Qertum/qertum/wiki/v1.2.0/Architecture).

OCSP and the CRLs remain public and share the certificate-request rate limit (100 requests per caller per 60 seconds,
queue 10 by default). GET and POST under both OCSP aliases, and the full and delta CRL routes (from 1.0.0), use that
same quota; anonymous callers are keyed by client address. A throttled request receives HTTP 429 before certificate-status
lookup, CRL building or response signing. CRL fetchers normally download once per CRL lifetime, so the limit only bites
on a client that polls in a loop.

## See also

- [Using the Web UI](/Qertum/qertum/wiki/v1.2.0/Using-the-Web-UI)
- [Using the CLI](/Qertum/qertum/wiki/v1.2.0/Using-the-CLI)
- [Configuration Reference](/Qertum/qertum/wiki/v1.2.0/Configuration-Reference)
