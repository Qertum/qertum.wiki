> Documentation for Qertum **1.3.0**. [Latest documentation](/Qertum/qertum/wiki/Home) · [All versions](/Qertum/qertum/wiki/Versions)

# CLI: Managing Certificates

`qca cert` works on issued certificates, `qca bulk` revokes or renews many at once, and `qca notices` lists expiry and renewal warnings. The web UI counterparts are [Managing Certificates](/Qertum/qertum/wiki/v1.3.0/Web-UI-Managing-Certificates) and [Dashboard and Notices](/Qertum/qertum/wiki/v1.3.0/Web-UI-Dashboard-and-Notices).

## Finding certificates

| Command | What it does | Needs |
|---|---|---|
| `qca cert list [--status issued\|expired\|revoked\|rejected\|all] [--page N] [--page-size N]` | One page of certificates; revoked and all add revocation date and reason | `certificates.view` |
| `qca cert inventory` | Every issued certificate with its real key, issuer signature, chain status and expiry, read from the certificate itself (`--output json` for an export) | `certificates.view` |
| `qca cert history <id>` | Lifecycle events, renewals, notification deliveries and ACME order history; sections you may not see are marked withheld | `certificates.view` |

## Downloading

| Command | What it does | Needs |
|---|---|---|
| `qca cert download-cert <id> -F pem\|crt\|cer\|p7b\|pfx [--out <file>\|-] [--pqc]` | The certificate; `pfx` bundles the private key (password from `--pfx-password`) and is audited | `certificates.view`; requester or admin for `pfx` |
| `qca cert download-key <id> [--out <file>\|-] [--pqc]` | The unencrypted private key PEM, audited. Not for ACME and EST certificates: the CA never held that key | requester or admin |

```bash
qca cert download-cert <id> -F pem -f www.example.com.pem
```

`pem`, `crt`, `cer` and `p7b` never carry a key. `--pqc` picks the post-quantum certificate of a paired issuance. A download is recorded as a retrieval in the certificate's observations.

## Renewing

`qca cert renew <id>` (`certificates.create`) files a new Pending request copying the common name, type, algorithm, names and validity; the original stays untouched and the renewal still needs approval. Renewing the root (type `RootCA`) gives the CA a new key under the same name and needs `certificates.ca`; see [CLI: Issuers and Trust](/Qertum/qertum/wiki/v1.3.0/CLI-Issuers-and-Trust).

## Metadata and notes

| Command | What it does | Needs |
|---|---|---|
| `qca cert metadata show <id>` | Owner team, contact email, purpose, target system, ticket and compatibility note (`Unknown` when not recorded) | `certificates.view` |
| `qca cert metadata set <id> [--owner-team] [--contact-email] [--purpose] [--target-system] [--ticket] [--compatibility-note]` | Replace the whole set: an option left out is cleared, so run `show` first | requester, `certificates.manage` or admin |
| `qca cert note add <id> --text <text>` | Add a note to the timeline (at most 200 per request) | `certificates.view` |
| `qca cert note edit <id> <note-id> --text`, `qca cert note delete <id> <note-id>` | Change or delete your own note | the note's author |

Never put keys or secrets in metadata or notes.

## Where it is deployed

`qca cert observations <id>` shows where a certificate was seen, `qca cert acknowledge` reports an install, and `qca cert probe show|history|now|exclude` covers the endpoint probe. They are described in [CLI: Deployment Tracking](/Qertum/qertum/wiki/v1.3.0/CLI-Deployment-Tracking).

## Bulk operations

`qca bulk revoke` and `qca bulk renew` only **preview** by default: they freeze the matching certificates, print how many match and what was left out, and print the exact `qca bulk execute <id> --confirm-count N` line to run. Nothing changes until you run it, and the count must match what the preview showed.

| Command | What it does | Needs |
|---|---|---|
| `qca bulk revoke --reason <reason>` + one of `--issuer`, `--template`, `--owner`, `--expires-within`, `--cn`, `--all` | Preview a revocation; `--yes --confirm-count N` runs it at once | `certificates.manage` |
| `qca bulk renew` + the same selectors | Preview renewals: one Pending request per certificate. CA certificates, ACME and EST certificates and ones that already have a renewal are left out | `certificates.create` |
| `qca bulk execute <id> --confirm-count N [--wait] [--timeout]` | Run a preview (it expires after `BulkOperations:PreviewTtlMinutes`, 60 by default) | the kind's permission; creator or admin |
| `qca bulk show <id>`, `qca bulk list [--page]`, `qca bulk cancel <id>` | One operation with failed items; your operations (an admin sees all); cancel a preview | creator or admin |

```bash
qca bulk renew --expires-within 30
qca bulk execute <id> --confirm-count 42 --wait    # 0 done, 1 errors, cancelled or expired, 3 timed out
```

The creator's stable identity subject determines access to a bulk operation. Legacy operations without a subject are accessible only to administrators; matching a display name does not grant access. A bulk revoke needs a second administrator's approval when two-person approval is on ([CLI: Requesting and Approving](/Qertum/qertum/wiki/v1.3.0/CLI-Requesting-and-Approving#two-person-approval)).

## Notices

`qca notices list [--status open|resolved|all] [--kind expiring|stalled|failed|not-deployed]` (`certificates.view`) lists the notices raised for certificates nearing expiry, renewals that stall or fail, and renewals not seen deployed. A notice closes by itself when its situation ends. The contact is the owner team and email in the certificate's metadata.
