> Documentation for Qertum **1.2.0**. [Latest documentation](/Qertum/qertum/wiki/Home) · [All versions](/Qertum/qertum/wiki/Versions)

# CLI: ACME and EST

`qca acme` and `qca est` manage the two enrollment protocols: the credentials clients use and the history that explains a failure. Setting up a client is described on [Requesting Certificates](/Qertum/qertum/wiki/v1.2.0/Web-UI-Requesting-Certificates) and [Notifications and ACME Orders](/Qertum/qertum/wiki/v1.2.0/Web-UI-Notifications-and-ACME-Orders).

## ACME

| Command | What it does | Needs |
|---|---|---|
| `qca acme eab list` | External account binding credentials and which ACME account each is bound to | `settings.edit` |
| `qca acme eab create [--description]` | A new credential; its MAC key is shown **once** | `settings.edit` |
| `qca acme eab enable <id>`, `disable <id>`, `delete <id>` | Allow or refuse new-account registration with it; delete it for good | `settings.edit` |
| `qca acme orders list [--search] [--failing] [--page] [--page-size]` | Orders, newest first, with the category of the last failed attempt | `settings.edit` |
| `qca acme orders show <id>` | One order: authorizations, challenges, attempts and the diagnostic history | `settings.edit` |

```bash
qca acme eab create --description "platform team"
# hand the kid and MAC key to the client, for example certbot --eab-kid <kid> --eab-hmac-key=<hmac-key>
qca acme orders list --failing --page-size 20
qca acme orders show <order-id>
```

One credential binds one ACME account, once.

## EST

| Command | What it does | Needs |
|---|---|---|
| `qca est credentials list` | Enrollment credentials (username, description, enabled); passwords are never listed | `settings.edit` |
| `qca est credentials create --username <name> [--description] [--password-stdin]` | A new HTTP Basic credential for `/simpleenroll` | `settings.edit` |
| `qca est credentials enable <id>`, `disable <id>`, `delete <id>` | Allow or refuse logins; delete for good (issued certificates are not revoked) | `settings.edit` |
| `qca est credentials activity <id> [--page]` | Refused logins and enrollments recorded for it, each with a hint for fixing it | `settings.edit` |
| `qca est peer-recording show\|set on\|off` | Whether an enrollment records the device's IP address as a deployment observation (on by default) | show: `settings.edit`; set: admin |

`qca est credentials create --username device` reads the enrollment password from a hidden terminal prompt. For automation, pipe one line from a secret manager and add `--password-stdin`. The former `--password` and `-p` options are refused because arguments appear in process lists and shell history. The command still prints the created password once; protect its output as a secret.

Turning peer recording off stops new recordings; addresses already recorded stay until retention removes them.
