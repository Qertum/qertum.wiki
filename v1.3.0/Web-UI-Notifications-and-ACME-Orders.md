> Documentation for Qertum **1.3.0**. [Latest documentation](/Qertum/qertum/wiki/Home) · [All versions](/Qertum/qertum/wiki/Versions)

# Notifications and ACME Orders

Part of [Using the Web UI](/Qertum/qertum/wiki/v1.3.0/Using-the-Web-UI). Both pages need `settings.edit`. Notifications push Qertum's events out to other systems and to people; ACME orders let you see what ACME clients asked for and why one is stuck.

## Notifications

**Notifications** tells other systems and people whenever something happens in Qertum: a certificate is issued or revoked, a setting changes, an issuer is touched, a notice is raised. A **subscription** chooses *what* to send once, and sends it to one or more **targets**, each on its own channel:

- **Webhook**: an HTTP POST of the event to a URL of yours. Use it to feed a SIEM, open a ticket or kick off a deployment.
- **Email**: a plain-text message to a list of addresses, through the SMTP server your operator configured.
- **Slack**: a formatted message in a Slack channel, through a Slack incoming webhook.

Microsoft Teams is planned for 1.6.0, as a further channel of the same subscriptions.

![A new subscription with a webhook and an email target](https://raw.githubusercontent.com/wiki/Qertum/qertum/v1.3.0/images/notification-form.png)

The page has four tabs. **Subscriptions** lists every subscription with a badge per channel and offers **Test**, **Edit** and **Delete**. **Webhook**, **Email** and **Slack** show the recent deliveries of that channel (status, attempts, last error), and hold that channel's own setup.

**New subscription** asks for:

- **Name**: for your own reference, for example *Expiry alerts*.
- **Event family**: a subscription receives one family: *CertificateRequest*, *Settings*, *Template*, *Policy*, *KeyAccess*, *Issuer*, *BulkOperation*, *Notice*, *Audit* or *Approval*.
- **Events**: narrow it to chosen events of that family (for the certificate family: Created, Approved, Rejected, Issued, Renewed, Revoked, Updated, Deleted). Select none to receive every event in the family, including ones added later.
- **Enabled**: switch the whole subscription off without deleting it.
- **Channels**: one or more targets. Each can be switched off or removed on its own.
  - **Add webhook**: the **URL** may hold placeholders, substituted for each delivery, such as `{event}`, `{commonName}`, `{status}`, `{certificateType}`, `{keyAlgorithm}`, `{ownerTeam}`, `{ticketReference}`, `{serialNumber}`, `{validTo}` and `{timestamp}`; query parameters are not covered by the signature, so treat them as informational. An optional **signing secret** adds an `X-Webhook-Signature: sha256=<hmac>` header, an HMAC-SHA256 of the request body, so your receiver can check that the message came from Qertum and was not altered. The secret is stored encrypted and never shown again; leave the field blank when editing to keep it.
  - **Add email**: up to 20 **recipients**, one per line. Every recipient gets the message as a blind copy, so they do not see each other. For the *Notice* family, **Also send to the certificate's contact** adds the contact email recorded on the certificate. The button appears only when email is configured on this server.
  - **Add Slack**: the Slack **incoming-webhook URL** (see [Slack deliveries](#slack-deliveries)). It is stored encrypted and shown only masked afterwards, as `hooks.slack.com/services/T…/B…/••••`; leave the field empty when editing to keep it, or paste a new one to replace it.

**Test** sends a sample event of the subscription's family, marked *Test notification*, to each enabled target, so you can check a receiver or a mailbox before a real event happens.

Deliveries are made by a background worker. If a target fails, Qertum retries with a growing delay (30 seconds, then doubling, up to a day) and marks the delivery **failed** after 5 attempts, so a short outage on your side does not lose events; a refusal that retrying cannot fix (an SMTP 5xx answer, a Slack channel that no longer exists) fails at once. Failed deliveries show up under *Attention required* on the [Dashboard](/Qertum/qertum/wiki/v1.3.0/Web-UI-Dashboard-and-Notices). Finished deliveries are kept for `Notifications__DeliveryRetentionDays` (90) days.

### Webhook deliveries

Each webhook delivery is a POST with a 10 second timeout, and carries `X-Webhook-Event` and `X-Webhook-Delivery` headers so your receiver can tell events apart and ignore a repeat. The body and headers are the same as for the webhooks of Qertum 1.0.

A webhook can only reach destinations your administrators allow. By default any **public** address is allowed and internal ones are not, so a misconfigured webhook cannot be used to probe your private network. On the **Webhook** tab an `admin` sees **Webhook destinations**: the **public destination mode** (*Any public origin*, the default, *Listed public origins only*, or the JSON configuration default) and **exact-origin rules** that allow a specific origin, public or internal, so a receiver on your own network can be reached deliberately. Each change there applies at once.

### Email deliveries

The SMTP server is not set in the web UI: the operator sets it in the environment of the API service and the queue consumer (see [Configuration Reference](/Qertum/qertum/wiki/v1.3.0/Configuration-Reference#notifications)). Until then the **Email** tab says which variables to set and email targets cannot be added. When SMTP is configured without encryption, the tab shows a warning. Mail goes through that server only; the webhook destination rules do not apply to it.

The subject is the event's title and the certificate or item name; the body lists the event's fields, who did it, when, and a link back to the item in the web UI when `Notifications__PublicWebUrl` is set. A recipient the server refuses is noted on the delivery while the others still get the message.

### Slack deliveries

A Slack target posts to one channel through a Slack **incoming webhook**. To get its URL:

1. At [api.slack.com/apps](https://api.slack.com/apps), choose **Create New App** → **From scratch**, name it (for example *Qertum*) and pick your workspace.
2. Under **Incoming Webhooks**, switch **Activate Incoming Webhooks** on, then **Add New Webhook to Workspace** and choose the channel.
3. Copy the webhook URL, `https://hooks.slack.com/services/T…/B…/…`, into **Add Slack**.

Workflow Builder webhooks (`https://hooks.slack.com/triggers/…`) take a different message format and are refused. Qertum accepts only `https://hooks.slack.com/services/<workspace>/<app>/<token>`, without a port, query or fragment.

**The URL is a credential**: anyone who has it can post to the channel. Qertum stores it encrypted, never returns it (the web UI and `qca` show only the masked form), never writes it to a log, the audit log or a delivery row, and reads it from the target at each attempt, so a delivery that is retried after you replace the URL uses the new one. If the URL leaks, remove the webhook in the Slack app, add a new one and paste it into the target.

Under the **Listed public origins only** destination mode, an `admin` first adds an exact-origin rule for `https://hooks.slack.com` (port 443) on the **Webhook** tab; until then Slack targets are refused with that instruction. Under *Any public origin* nothing is needed.

Each message has the event's title as a header, its fields, the detail (for example *Test notification*), who did it and when, and an **Open in Qertum** button when `Notifications__PublicWebUrl` is set. Slack shows the title and item name in its notifications. Event values are escaped, so a certificate name can never become an `@channel` mention or a link. For example:

```text
Certificate issued
Common name             Days left
web01.example.com       365
alice · 2026-12-08 10:30 UTC
[ Open in Qertum ]
```

What Slack answers decides what happens to the delivery; the **Slack** tab shows Slack's own code as the last error:

| Slack answers | Delivery | What to do |
|---|---|---|
| `200 ok` | delivered | |
| `429` (rate limited) | retried after the delay Slack asks for | nothing; Slack allows about one message per second per webhook |
| `5xx`, timeout, network error | retried with the growing delay | nothing, unless it persists |
| `404 channel_not_found`, `410 channel_is_archived` | failed at once | point the webhook at a live channel, or add a new webhook |
| `403 invalid_token`, `404 no_service`, `403 action_prohibited` | failed at once | the webhook was removed or the app uninstalled: add a new webhook and replace the URL |
| `400 invalid_payload` | failed at once | report it: Qertum built a message Slack did not accept |

A message posted to Slack is stored by Slack under your workspace's retention; see [Compliance](/Qertum/qertum/wiki/v1.3.0/Compliance).

### From the command line

`qca notifications` manages the same subscriptions (see [Using the CLI](/Qertum/qertum/wiki/v1.3.0/Using-the-CLI)). A subscription is created on its own and its targets are added one by one, each channel with its own options:

```bash
qca notifications subscriptions create --name expiry --family Notice
qca notifications targets add webhook <subscription-id> --url https://hooks.example.com/qertum --secret <secret>
qca notifications targets add email <subscription-id> --to pki@example.com --include-contact
printf '%s' "$SLACK_WEBHOOK_URL" | qca notifications targets add slack <subscription-id> --slack-url -
```

`--slack-url -` reads the Slack URL from standard input, which keeps it out of shell history and process listings; `qca notifications targets update slack <subscription-id> <target-id> --slack-url -` replaces it, and leaving `--slack-url` out keeps it.
 The 1.0 `/v1/webhooks` API and `qca webhooks` keep working until 2.0 for subscriptions that have exactly one webhook target.

## ACME orders

When ACME clients (certbot, acme.sh, cert-manager) request certificates, each request is an **order**. The **ACME orders** page lists them.

![The ACME orders page with search and a failing-only filter](https://raw.githubusercontent.com/wiki/Qertum/qertum/v1.3.0/images/acme-orders.png)

- Search by **name** or **account id**.
- Tick **Failing only** to see just the orders that are stuck or failed.
- The table shows the **names** requested, the order **status**, when it was **created** (UTC) and the **last failure**, if any.

Open an order to see its **authorizations** (the names and challenges the client has to prove), the linked **certificate request**, and the order's **history**. For a failing order this is where to look first when a certbot run hangs. Typical causes are a name that does not resolve from the CA, a firewall between the CA and the client, or an http-01 challenge target outside the networks allowed in [Settings](/Qertum/qertum/wiki/v1.3.0/Web-UI-Settings#acme).

ACME orders also appear in the normal request lists, as **Pending** requests waiting for approval unless automatic ACME approval is on, and in the [audit log](/Qertum/qertum/wiki/v1.3.0/Web-UI-Audit-Log).

## See also

- [Requesting Certificates](/Qertum/qertum/wiki/v1.3.0/Web-UI-Requesting-Certificates#the-acme-route) for the page that shows ACME clients the directory URL.
- [Using the REST API](/Qertum/qertum/wiki/v1.3.0/Using-the-REST-API) if you would rather poll than receive webhooks.
