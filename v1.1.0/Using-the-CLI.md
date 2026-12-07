> Documentation for Qertum **1.1.0**. [Latest documentation](/Qertum/qertum/wiki/Home) · [All versions](/Qertum/qertum/wiki/Versions)

# Using the CLI (`qca`)

Run `qca version` to see the client version and, when signed in, the server version. Use `--output json` for machine-readable output. `qca --version` reports the client version without contacting the server.

The JSON object has `clientVersion`, `server` (an object with `version` and `commit`, or null), `serverStatus` (`available`, `not-signed-in`, or `unavailable`) and `majorMinorMismatch` (true, false, or null when versions cannot be compared). A server request failure returns exit code 1 and still prints JSON.

## Getting `qca`

Every release on GitHub since the third release candidate carries `qca` as one executable file for Linux (x64 and arm64, packed in a `.tar.gz`) and Windows (x64). It includes everything it needs, so no .NET install is required. From 1.1.0 it is compiled to native code, so it starts in a few milliseconds and is about a third of the earlier size. The Linux builds need glibc 2.27 or newer: RHEL, Rocky or AlmaLinux 8, Ubuntu 18.04, Debian 10 and later all qualify; Alpine (musl) does not. macOS builds are not published yet.

1. From the release page, download `SHA256SUMS`, `SHA256SUMS.sigstore.json` and the file for your machine: `qca.exe` (Windows x64), `qca-linux-x64.tar.gz` or `qca-linux-arm64.tar.gz`. The release names the version; the file names stay the same in every release.
2. Check that `SHA256SUMS` is signed by us ([Verify a Release](/Qertum/qertum/wiki/v1.1.0/Verify-a-Release), from 1.0.0), then check your file against it:
   - Linux: `sha256sum --ignore-missing -c SHA256SUMS` should print `OK` for the file you downloaded.
   - Windows (PowerShell): `(Get-FileHash .\qca.exe -Algorithm SHA256).Hash` must equal its line in `SHA256SUMS` (the comparison ignores case).
3. Linux: unpack it and put `qca` on your `PATH`, for example `tar xzf qca-linux-x64.tar.gz && sudo mv qca /usr/local/bin/` (the archive holds the executable `qca`, its `LICENSE` and `THIRD-PARTY-NOTICES.txt`). Windows: put `qca.exe` in a folder on your `PATH`; its licence notices are the release's `THIRD-PARTY-NOTICES.txt`.
4. `qca --version` prints the release and the source commit, for example `1.1.0+<commit>`.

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

Use `--output json` in scripts. Errors print the reason and, when the server sent one, a `correlation id:` line; quote it when you report a problem.

## Signing in

```bash
qca auth login      # prints a code and a URL; open it in any browser and approve
qca auth status     # who you are and when the session expires
qca auth logout     # revokes the refresh token and clears the saved session
```

`login` uses the OAuth device authorization flow, so it works over SSH and on machines without a browser. The session is saved in your user profile (on Linux and macOS readable by your account only) and refreshed automatically. For unattended jobs, pass a token with `--token` or `QERTUM_TOKEN` instead; see [Using the REST API](/Qertum/qertum/wiki/v1.1.0/Using-the-REST-API#getting-a-token).

If your organisation requires stronger authentication for sensitive operations (key download, issuer changes, bulk revoke, policy publish), the command refuses and prints the exact `qca auth login` line to run with the required options.

## Everyday tasks

```bash
# ask whether policy would accept a request, without creating anything
qca requests create --common-name www.example.com --san www.example.com --type WebServer --dry-run

# create it; it waits as Pending until someone approves
qca requests create -n www.example.com --san www.example.com -T WebServer -k ECDSA-P256

# show every property of it, including the validity it asks for or the default it will get
qca requests show <id>

# approve, and wait until it is issued
qca requests approve <id> --wait

# download the certificate (PEM, CRT, CER, P7B or PFX)
qca cert download-cert <id> -F pem -f www.example.com.pem

# renew, history, listing
qca cert renew <id>
qca cert history <id>
qca cert list --status issued
qca cert inventory
```

Exit codes are meaningful in scripts. For example `requests create --dry-run` exits 0 when the request would be accepted and 2 when policy would reject it; `requests approve --wait` exits 0 when everything was issued, 1 on a rejection or failed call, and 3 on timeout while still in progress. Every command's `--help` lists its **Needs** (permissions), **Exit codes** and an **Example**.

## Command groups

| Group | Purpose |
|---|---|
| `requests` | List, create, approve and deny certificate requests |
| `cert` | Inventory, list, download certificate or key, renew, history, metadata and notes |
| `ca` | CA certificate info, CRL and delta CRL, who may approve CA-capable requests |
| `issuers` | List and inspect issuers, create and renew intermediates (`qca issuers renew <id>`: new key, same name), rollover, trust bundle |
| `root` | Offline root CA: create it, sign intermediate request files and its CRL, with no server |
| `bulk` | Preview and run bulk revoke or renew |
| `policies` | Issuance policies: draft, publish, archive |
| `pqc` | Post-quantum enforcement stage and exceptions (admin) |
| `acme` | ACME external account bindings and order diagnostics |
| `est` | EST enrollment credentials |
| `notifications` | Notification subscriptions (`subscriptions`), their targets with one subcommand per channel (`targets add webhook <id> --url …`, `targets add email <id> --to …`), test sends, delivery history, channel status |
| `webhooks` | 1.0 webhook subscriptions (deprecated until 2.0; use `notifications`) and allowed destinations |
| `notices` | Expiry and stalled-renewal notices |
| `approvals` | Two-person approval of sensitive operations |
| `permissions` | Role permissions; `permissions me` shows your own |
| `audit` | Audit log, chain checkpoint, and offline verification of copied log files |
| `doctor` | Read-only check that the CA can be reached, trusted and used from this machine |

Run `qca <group> --help` for the commands in a group.

`qca est credentials create --username device` reads the enrollment password from a hidden terminal prompt.
For automation, pipe one line from a secret manager and add `--password-stdin`. The former `--password` and `-p`
options are refused because arguments appear in process lists and shell history. The command still prints the
created password once; protect its output as a secret.

## Bulk operations

`qca bulk revoke` and `qca bulk renew` only **preview** by default: they print how many certificates match and the exact `qca bulk execute <id> --confirm-count N` line to run. Nothing changes until you run it, and the count must match what the preview showed.

The creator's stable identity subject determines access to a bulk operation. Legacy operations without a subject
are accessible only to administrators; matching a display name does not grant access.

## First checks

`qca doctor` is the quickest way to see why something does not work from a given machine. It checks, in order, that the API and identity provider are reachable, your session, the issuers, whether this machine trusts the root, enrollment, CRL freshness and the server's own attention report. It exits 0 when clean, 2 with warnings only, and 1 on a failure.

## See also

- [Using the Web UI](/Qertum/qertum/wiki/v1.1.0/Using-the-Web-UI)
- [Using the REST API](/Qertum/qertum/wiki/v1.1.0/Using-the-REST-API)
- [Troubleshooting](/Qertum/qertum/wiki/v1.1.0/Troubleshooting)
