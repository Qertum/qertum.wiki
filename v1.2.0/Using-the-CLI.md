> Documentation for Qertum **1.2.0**. [Latest documentation](/Qertum/qertum/wiki/Home) · [All versions](/Qertum/qertum/wiki/Versions)

# Using the CLI (`qca`)

Run `qca version` to see the client version and, when signed in, the server version. Use `--output json` for machine-readable output. `qca --version` reports the client version without contacting the server.

The JSON fields are described in [Automation and Scripting](/Qertum/qertum/wiki/v1.2.0/CLI-Automation-and-Scripting#version-checks-in-a-pipeline).

When signed in, `qca version` also prints an `Update:` line: `disabled`, `development`, `unreachable`, `up-to-date` or `update-available` with the latest version. The state never changes the exit code; `qca doctor` warns when a newer release is available. An administrator switches the check with `qca ca update-check set on|off`; `qca ca update-check show` prints the current setting.

## Getting `qca`

Every release on GitHub since the third release candidate carries `qca` as one executable file for Linux (x64 and arm64, packed in a `.tar.gz`) and Windows (x64). It includes everything it needs, so no .NET install is required. From 1.1.0 it is compiled to native code, so it starts in a few milliseconds and is about a third of the earlier size. The Linux builds need glibc 2.27 or newer: RHEL, Rocky or AlmaLinux 8, Ubuntu 18.04, Debian 10 and later all qualify; Alpine (musl) does not. macOS builds are not published yet.

1. From the release page, download `SHA256SUMS`, `SHA256SUMS.sigstore.json` and the file for your machine: `qca.exe` (Windows x64), `qca-linux-x64.tar.gz` or `qca-linux-arm64.tar.gz`. The release names the version; the file names stay the same in every release.
2. Check that `SHA256SUMS` is signed by us ([Verify a Release](/Qertum/qertum/wiki/v1.2.0/Verify-a-Release), from 1.0.0), then check your file against it:
   - Linux: `sha256sum --ignore-missing -c SHA256SUMS` should print `OK` for the file you downloaded.
   - Windows (PowerShell): `(Get-FileHash .\qca.exe -Algorithm SHA256).Hash` must equal its line in `SHA256SUMS` (the comparison ignores case).
3. Linux: unpack it and put `qca` on your `PATH`, for example `tar xzf qca-linux-x64.tar.gz && sudo mv qca /usr/local/bin/` (the archive holds the executable `qca`, its `LICENSE` and `THIRD-PARTY-NOTICES.txt`). Windows: put `qca.exe` in a folder on your `PATH`; its licence notices are the release's `THIRD-PARTY-NOTICES.txt`.
4. `qca --version` prints the release and the source commit, for example `1.2.0+<commit>`.

The Windows file is not signed with a code-signing certificate, so Windows SmartScreen may say "Windows protected your PC" the first time it runs: choose **More info**, then **Run anyway**, after checking the file against `SHA256SUMS`. On Linux the file needs libssl, which every common distribution has; it does not need libicu. `qca` is not inside the container images.

`qca` is the command line client for Qertum. It talks to the REST API, so it needs the same permissions as the matching web page, and everything it does is audited like a web action.

## Pointing it at your CA

`qca` needs the API address and, to sign in, the identity provider address. Either pass them on each command or set environment variables:

| Option | Environment variable | Example |
|---|---|---|
| `-a, --api-url` | `QERTUM_API_URL` | `http://qertum.example.org:8082` |
| `-i, --identity-url` | `QERTUM_IDENTITY_URL` | `http://qertum.example.org:8081` |
| `-t, --token` | `QERTUM_TOKEN` | A bearer token; bypasses the saved session |
| `-o, --output` | | `table` (default) or `json` |

Use `--output json` in scripts ([Automation and Scripting](/Qertum/qertum/wiki/v1.2.0/CLI-Automation-and-Scripting)). Errors print the reason and, when the server sent one, a `correlation id:` line; quote it when you report a problem.

## Signing in

```bash
qca auth login      # prints a code and a URL; open it in any browser and approve
qca auth status     # who you are and when the session expires
qca auth logout     # revokes the refresh token and clears the saved session
```

`login` uses the OAuth device authorization flow, so it works over SSH and on machines without a browser. The session is saved in your user profile (on Linux and macOS readable by your account only) and refreshed automatically. For unattended jobs, pass a token with `--token` or `QERTUM_TOKEN` instead; see [Using the REST API](/Qertum/qertum/wiki/v1.2.0/Using-the-REST-API#getting-a-token).

If your organisation requires stronger authentication for sensitive operations (key download, issuer changes, bulk revoke, policy publish, data-subject export and erasure), the command refuses and prints the exact `qca auth login` line to run with the required options.

## Command groups

Each area has its own page with the commands, the permissions they need and typical sequences. `qca <group> --help` lists a group's commands, and every command's `--help` says what it **Needs**, its **Exit codes** and an **Example**.

| Group | Purpose | Page |
|---|---|---|
| `requests` | List, create, approve and deny certificate requests | [Requesting and Approving](/Qertum/qertum/wiki/v1.2.0/CLI-Requesting-and-Approving) |
| `approvals` | Two-person approval of sensitive operations | [Requesting and Approving](/Qertum/qertum/wiki/v1.2.0/CLI-Requesting-and-Approving#two-person-approval) |
| `cert` | Inventory, list, download certificate or key, renew, history, metadata, notes, observations and probe results | [Managing Certificates](/Qertum/qertum/wiki/v1.2.0/CLI-Managing-Certificates) |
| `bulk` | Preview and run bulk revoke or renew | [Managing Certificates](/Qertum/qertum/wiki/v1.2.0/CLI-Managing-Certificates#bulk-operations) |
| `notices` | Expiry, stalled-renewal and not-deployed notices | [Managing Certificates](/Qertum/qertum/wiki/v1.2.0/CLI-Managing-Certificates#notices) |
| `policies` | Issuance policies: draft, publish, archive | [Templates and Policies](/Qertum/qertum/wiki/v1.2.0/CLI-Templates-and-Policies) |
| `issuers` | List and inspect issuers, create and renew intermediates, retire and archive, trust bundle | [Issuers and Trust](/Qertum/qertum/wiki/v1.2.0/CLI-Issuers-and-Trust) |
| `ca` | CA certificate info, CRL base, CA-wide settings | [Issuers and Trust](/Qertum/qertum/wiki/v1.2.0/CLI-Issuers-and-Trust#ca-settings-and-crl) |
| `root` | Offline root CA: create it, sign intermediate request files and its CRL, with no server | [Issuers and Trust](/Qertum/qertum/wiki/v1.2.0/CLI-Issuers-and-Trust#offline-root) |
| `pqc` | Post-quantum enforcement stage, exceptions and report | [Post-Quantum](/Qertum/qertum/wiki/v1.2.0/CLI-Post-Quantum) |
| `acme` | ACME external account bindings and order diagnostics | [ACME and EST](/Qertum/qertum/wiki/v1.2.0/CLI-ACME-and-EST) |
| `est` | EST enrollment credentials and peer recording | [ACME and EST](/Qertum/qertum/wiki/v1.2.0/CLI-ACME-and-EST#est) |
| `notifications` | Subscriptions, their webhook, email and Slack targets, test sends, delivery history, channels | [Notifications](/Qertum/qertum/wiki/v1.2.0/CLI-Notifications) |
| `webhooks` | 1.0 webhook subscriptions (deprecated until 2.0) and allowed webhook destinations | [Notifications](/Qertum/qertum/wiki/v1.2.0/CLI-Notifications#webhook-destinations-and-the-10-commands) |
| `permissions` | Role permissions; `permissions me` shows your own | [Access and Audit](/Qertum/qertum/wiki/v1.2.0/CLI-Access-and-Audit) |
| `audit` | Audit log, chain checkpoint, offline verification of copied log files | [Access and Audit](/Qertum/qertum/wiki/v1.2.0/CLI-Access-and-Audit#audit-log) |
| `data-subject` | Export and erase one person's data (GDPR) | [Access and Audit](/Qertum/qertum/wiki/v1.2.0/CLI-Access-and-Audit#personal-data-gdpr) |
| `probe` | Endpoint probe settings | [Deployment Tracking](/Qertum/qertum/wiki/v1.2.0/CLI-Deployment-Tracking#endpoint-probe) |
| `sites` | Sites that place observed addresses | [Deployment Tracking](/Qertum/qertum/wiki/v1.2.0/CLI-Deployment-Tracking#sites-geolocation-and-the-map) |
| `geolocation` | The embedded IP geolocation database | [Deployment Tracking](/Qertum/qertum/wiki/v1.2.0/CLI-Deployment-Tracking#sites-geolocation-and-the-map) |
| `map` | The deployment map's places | [Deployment Tracking](/Qertum/qertum/wiki/v1.2.0/CLI-Deployment-Tracking#sites-geolocation-and-the-map) |
| `auth` | Sign in, status, sign out | [Signing in](#signing-in) on this page |
| `version` | Client and server versions | [Getting qca](#getting-qca) on this page |
| `doctor` | Read-only check that the CA can be reached, trusted and used from this machine | [First checks](#first-checks) on this page |

Exit codes, JSON output, tokens for pipelines and waiting for a result are on [Automation and Scripting](/Qertum/qertum/wiki/v1.2.0/CLI-Automation-and-Scripting).

## Everyday tasks

```bash
qca requests create -n www.example.com --san www.example.com -T WebServer -k ECDSA-P256   # waits as Pending
qca requests approve <id> --wait                                                         # issue it
qca cert download-cert <id> -F pem -f www.example.com.pem
qca cert renew <id>
qca cert list --status issued
```

## First checks

`qca doctor` is the quickest way to see why something does not work from a given machine. It checks, in order, that the API and identity provider are reachable, your session, the issuers, whether this machine trusts the root, enrollment, CRL freshness and the server's own attention report. It exits 0 when clean, 2 with warnings only, and 1 on a failure.

## See also

- [Automation and Scripting](/Qertum/qertum/wiki/v1.2.0/CLI-Automation-and-Scripting)
- [Using the Web UI](/Qertum/qertum/wiki/v1.2.0/Using-the-Web-UI)
- [Using the REST API](/Qertum/qertum/wiki/v1.2.0/Using-the-REST-API)
- [Troubleshooting](/Qertum/qertum/wiki/v1.2.0/Troubleshooting)
