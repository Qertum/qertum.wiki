> Documentation for Qertum **1.3.0**. [Latest documentation](/Qertum/qertum/wiki/Home) · [All versions](/Qertum/qertum/wiki/Versions)

# CLI: Requesting and Approving Certificates

`qca requests` files and approves certificate requests; `qca approvals` handles two-person approval of sensitive operations. The web UI counterparts are [Requesting Certificates](/Qertum/qertum/wiki/v1.3.0/Web-UI-Requesting-Certificates), [Approving Requests](/Qertum/qertum/wiki/v1.3.0/Web-UI-Approving-Requests) and [Access and Approvals](/Qertum/qertum/wiki/v1.3.0/Web-UI-Access-and-Approvals).

## Certificate requests

| Command | What it does | Needs |
|---|---|---|
| `qca requests list [--status all\|pending\|approved\|processing] [--page N] [--page-size N]` | List requests, newest first; the server filters | `certificates.view` |
| `qca requests show <id>` | Every property of one request: validity it asks for or the default it gets, key source, policy version, issuer, serials, revocation and failure reasons. Never a private key | `certificates.view` |
| `qca requests create` | File a request that waits as Pending. `--dry-run` creates nothing and says whether policy would accept it | `certificates.create` (+ `certificates.ca` for CA-capable templates) |
| `qca requests approve <ids>...` | Approve; `--wait` waits until issued; `--dry-run` prints each verdict | `certificates.manage` (+ `certificates.ca` for CA-capable templates) |
| `qca requests deny <ids>...` | Reject Pending (or Processing) requests | `certificates.manage` |

Every certificate-request route also needs `certificates.view`. The requester is always you, taken from your token.

```bash
# would policy accept it? exits 0 if yes, 2 if policy would reject it
qca requests create --common-name www.example.com --san www.example.com --type WebServer --dry-run

# create it; it waits as Pending until someone approves
qca requests create -n www.example.com --san www.example.com -T WebServer -k ECDSA-P256

# show it, then approve and wait for issuance (0 issued, 1 rejected or failed, 3 timed out while still issuing)
qca requests show <id>
qca requests approve <id> --wait --timeout 120
```

`--from-json <file>` takes the whole request as JSON, as the REST API does. `--algorithm` lists every accepted key algorithm in `qca requests create --help`; post-quantum choices are explained in [CLI: Post-Quantum](/Qertum/qertum/wiki/v1.3.0/CLI-Post-Quantum).

A request for a CA-capable template (for example `SubordinateCA`) is refused with rule `caPermission` without `certificates.ca`, and you cannot approve a request you filed (rule `selfApproval`) unless an administrator ran `qca ca approval set waived` ([CLI: Issuers and Trust](/Qertum/qertum/wiki/v1.3.0/CLI-Issuers-and-Trust)).

## Two-person approval

With two-person approval switched on, sensitive operations need a second administrator's approval first: key or PFX export by an administrator who is not the owner, issuer changes, bulk revoke, policy publish and data-subject erasure. The approval lets the requester perform that one operation, on that target, once, within 15 minutes by default; nothing runs on approval.

| Command | What it does | Needs |
|---|---|---|
| `qca approvals list [--status pending\|approved\|denied\|expired\|used] [--mine]` | Approval requests; an administrator sees everyone's | signed in |
| `qca approvals request <operation> [--target <id>] [--note <text>]` | Ask for approval. Operations: `key-export`, `pfx-export`, `issuer-create-intermediate`, `issuer-renew`, `issuer-install-certificate`, `issuer-upload-crl`, `issuer-make-default`, `issuer-retire`, `issuer-archive`, `issuer-delete`, `issuer-key-export`, `issuer-pfx-export`, `bulk-revoke`, `policy-publish`, `data-subject-erase` | the permission the operation itself needs |
| `qca approvals approve <id> [--note]`, `qca approvals deny <id> [--note]` | Decide someone else's request (never your own) | admin role |
| `qca approvals switch on\|off` | Turn two-person approval on or off (off by default; turning it off needs no approval) | admin role |

```bash
qca approvals request bulk-revoke --target <bulk-operation-id> --note "retiring the old issuer's leaves"
# a second administrator:
qca approvals list --status pending
qca approvals approve <approval-id> --note "checked the list"
# you, within the window:
qca bulk execute <bulk-operation-id> --confirm-count 120
```

With only one administrator, turning the switch on blocks those operations until it is turned off again.
