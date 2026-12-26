> Documentation for Qertum **1.3.0**. [Latest documentation](/Qertum/qertum/wiki/Home) · [All versions](/Qertum/qertum/wiki/Versions)

# CLI: Automation and Scripting

`qca` is built to run in pipelines: every command has a fixed exit code contract, JSON output, and a way to wait for an asynchronous result. The web UI's pages carry ready-made examples in their **Automation** folds.

## Signing in without a person

A pipeline passes a token with `--token` or `QERTUM_TOKEN` instead of `qca auth login`; it bypasses the saved session. How to get one from the identity provider with client credentials is in [Using the REST API](/Qertum/qertum/wiki/v1.3.0/Using-the-REST-API#getting-a-token). Never put a token on the command line in a shared log: prefer the environment variable. A machine token carries no interactive sign-in, so it is refused for operations that need step-up unless your identity provider stamps the required claims ([Identity Providers](/Qertum/qertum/wiki/v1.3.0/Identity-Providers)).

## Output

`--output json` (or `-o json`) prints the API contract instead of a table, on standard output; progress and warnings go to standard error. Errors print the reason and, when the server sent one, a `correlation id:` line: quote it when you report a problem.

```bash
qca cert inventory --output json | jq '.[] | select(.status == "Issued")'
```

## Exit codes

Every command's `--help` lists its **Needs** (permissions), **Exit codes** and an **Example**. The common pattern:

| Code | Meaning |
|---|---|
| 0 | Done (or, for a read, shown, also when empty) |
| 1 | Not signed in, refused, not found, or a call failed |
| 2 | A verdict rather than a failure: `requests create --dry-run` or `requests approve --dry-run` would be refused by policy, `doctor` found warnings only, `audit verify` could read nothing, `data-subject` got no field |
| 3 | `--wait` timed out while the work was still running |

```bash
qca requests create -n api.example.com --san api.example.com -T WebServer -k ECDSA-P256 --dry-run || exit $?
```

## Waiting for a final state

Issuance and bulk operations run in the background. `qca requests approve <id> --wait --timeout 120` and `qca bulk execute <id> --confirm-count N --wait` poll as the server's `Retry-After` hint says, print progress to standard error and exit 0 when done, 1 on a rejection or failure, 3 on timeout.

```bash
id=$(qca requests create -n api.example.com --san api.example.com -T WebServer -k ECDSA-P256 -o json | jq -r .id)
qca requests approve "$id" --wait --timeout 300
qca cert download-cert "$id" -F pem -f api.example.com.pem
```

## Secrets on standard input

Commands that take a secret read it from standard input or a hidden prompt, never from an argument, because arguments appear in process lists and shell history: `qca est credentials create --password-stdin`, `qca notifications targets add slack <id> --slack-url -`, and the offline root's passphrase prompts. Output that contains a secret (a created password, an ACME MAC key, a downloaded key) is printed once: protect it.

## Version checks in a pipeline

`qca version -o json` prints `clientVersion`, `server` (`version` and `commit`, or null), `serverStatus` (`available`, `not-signed-in` or `unavailable`), `majorMinorMismatch` (true, false, or null when versions cannot be compared) and `update` (the server's update check state, or null). A server request failure returns exit code 1 and still prints JSON.
