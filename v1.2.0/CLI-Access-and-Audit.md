> Documentation for Qertum **1.2.0**. [Latest documentation](/Qertum/qertum/wiki/Home) · [All versions](/Qertum/qertum/wiki/Versions)

# CLI: Access and Audit

`qca permissions` shows and grants role permissions, `qca audit` reads and verifies the audit log, and `qca data-subject` answers GDPR access and erasure requests. The web UI counterparts are [Access and Approvals](/Qertum/qertum/wiki/v1.2.0/Web-UI-Access-and-Approvals) and [Audit Log](/Qertum/qertum/wiki/v1.2.0/Web-UI-Audit-Log).

## Permissions

| Command | What it does | Needs |
|---|---|---|
| `qca permissions me` | Your roles and every permission, marked granted or not; look here first when something is refused | signed in |
| `qca permissions list` | Every role with its grants and when a token carrying it was last seen; `admin` shows `*` | admin |
| `qca permissions set <role> --permission <p>... \| --clear` | Replace the role's whole permission set; an unchanged set writes nothing | admin |

```bash
qca permissions set pki-operators --permission certificates.view --permission certificates.create
```

The permissions are listed on [Using the Web UI](/Qertum/qertum/wiki/v1.2.0/Using-the-Web-UI#the-layout). Changing a role's grants is on the step-up table when step-up is on.

## Audit log

| Command | What it does | Needs |
|---|---|---|
| `qca audit list [--page N] [--page-size N]` | Entries, newest first; there is no total, so raise `--page` until a page comes back empty | admin |
| `qca audit checkpoint` | The head of every audit hash chain now | admin |
| `qca audit verify <paths>... [--anchor <file>]` | Verify the hash chains of copied log files, offline: no server, no token | read access to the `.clef` files |

```bash
# keep a checkpoint off this host (a ticket, a vault) as the anchor
qca audit checkpoint --output json > anchor-2026-10-14.json
# later, on a copy of the audit-logs directory
qca audit verify ./audit-logs --anchor anchor-2026-10-14.json
```

`verify` detects an edited, deleted, inserted or swapped entry; a cut tail only with `--anchor`. It exits 0 when every chain is intact (and the anchor matched), 1 when a chain is broken or the anchor does not match, and 2 when nothing could be read or the anchor file is not valid. A checkpoint kept on the same volume as the logs proves little.

## Personal data (GDPR)

| Command | What it does | Needs |
|---|---|---|
| `qca data-subject export [--name] [--subject] [--email] [--address]` | Every value the CA database holds for one person, each marked as removed or kept by an erasure, with the reason; also what it does not cover | admin (+ step-up when on) |
| `qca data-subject erase [...] [--yes]` | Create an erasure and show its preview; nothing is erased without `--yes` | admin |
| `qca data-subject execute <id>` | Erase, once, within 24 hours of creating it | admin, step-up and two-person approval when on |

```bash
qca data-subject export --email alice@contoso.example --output json > alice.json
qca data-subject erase --email alice@contoso.example --address 192.0.2.10
qca data-subject execute <erasure-id>
```

Matching is exact: `--name` and `--email` ignore case, `--subject` is compared as is, `--address` in its normalized form. A command without any of the four exits 2. What an erasure removes and keeps, and why, is explained on [Compliance](/Qertum/qertum/wiki/v1.2.0/Compliance).
