> Documentation for Qertum **1.3.0**. [Latest documentation](/Qertum/qertum/wiki/Home) · [All versions](/Qertum/qertum/wiki/Versions)

# CLI: Notifications

`qca notifications` manages who hears about what: a **subscription** picks an event family (and optionally some of its events), and its **targets** deliver them by webhook, email or Slack. The web UI counterpart is [Notifications and ACME Orders](/Qertum/qertum/wiki/v1.3.0/Web-UI-Notifications-and-ACME-Orders). Everything here needs `settings.edit`.

## Subscriptions

| Command | What it does |
|---|---|
| `qca notifications subscriptions list [--channel webhook\|email\|slack]` | Every subscription with its family, events, state and targets |
| `qca notifications subscriptions get <id>` | One subscription with every target |
| `qca notifications subscriptions create -n <name> -F <family> [-e <event>]...` | A subscription; it delivers nothing until it has a target |
| `qca notifications subscriptions update <id> [--name] [-F] [-e]... [--enable\|--disable]` | Change only what you pass; `-e` replaces the event list |
| `qca notifications subscriptions delete <id>` | Delete it with its targets and pending deliveries (no confirmation; `update --disable` keeps it) |
| `qca notifications subscriptions test <id> [--target <id>]` | Send a sample event of the family to its enabled targets |

Families: `CertificateRequest`, `Notice`, `Approval`, `BulkOperation`, `Issuer`, `KeyAccess`, `Policy`, `Settings`, `Template`, `Audit`. `qca notifications subscriptions create --help` lists every event.

## Targets

A subscription has at most 10 targets.

| Command | What it does |
|---|---|
| `qca notifications targets list <id>` | Its targets: webhook URL and whether it is signed, email recipients, masked Slack URL |
| `qca notifications targets add webhook <id> --url <url> [--secret <secret>]` | POST each event to the URL; with a secret every delivery carries `X-Webhook-Signature` (HMAC-SHA256 of the body). The URL must pass the destination rules below |
| `qca notifications targets add email <id> --to <address>... [--include-contact]` | Email each event to 1–20 recipients (blind copies) through the operator's SMTP server; `--include-contact` (Notice family only) adds the certificate's contact email |
| `qca notifications targets add slack <id> --slack-url -` | Post each event to a Slack incoming webhook; `-` reads the URL from standard input so it stays out of shell history |
| `qca notifications targets update webhook\|email\|slack <id> <target-id> [...] [--enable\|--disable]` | Change only what you pass; `--secret ""` clears a webhook secret |
| `qca notifications targets remove <id> <target-id>` | Delete the target and its pending deliveries |

```bash
qca notifications subscriptions create -n expiry -F Notice -e CertificateExpiring
qca notifications targets add email <subscription-id> --to pki@example.com --include-contact
printf '%s' "$SLACK_WEBHOOK_URL" | qca notifications targets add slack <subscription-id> --slack-url -
qca notifications subscriptions test <subscription-id>
qca notifications deliveries --channel email --take 20
```

## Deliveries and channels

`qca notifications deliveries [--subscription <id>] [--channel] [--take N]` shows the delivery history, newest first: time, channel, event, status, attempts and the last error; never the payload, URL or recipients. `qca notifications channels` shows whether email is available (only when the operator set `Notifications__Email__Smtp__Host`) and warns when SMTP is unencrypted.

## Webhook destinations and the 1.0 commands

`qca webhooks` is the 1.0 command group, deprecated and kept until 2.0: `qca webhooks list|create|update|delete` manage 1.0 webhook subscriptions; use `qca notifications` instead.

Its `destinations` subcommands are current and decide where webhook targets may point (admin role):

| Command | What it does |
|---|---|
| `qca webhooks destinations list` | The public destination mode and every exact-origin rule |
| `qca webhooks destinations mode any-public\|listed-public\|default` | Allow any public HTTP(S) destination, only listed public origins, or go back to the configured default |
| `qca webhooks destinations add --url <origin> (--public \| --ip <address>...)` | A rule for one scheme, host and port: a public origin, or an internal one pinned to its addresses |
| `qca webhooks destinations enable <id>`, `disable <id>`, `delete <id>` | Switch a rule, or delete an administrator's rule (rules from configuration can only be disabled) |
