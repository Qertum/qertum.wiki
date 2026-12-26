> Documentation for Qertum **1.3.0**. [Latest documentation](/Qertum/qertum/wiki/Home) · [All versions](/Qertum/qertum/wiki/Versions)

# Dashboard and Notices

Part of [Using the Web UI](/Qertum/qertum/wiki/v1.3.0/Using-the-Web-UI). These two pages answer "does anything need me?" without opening individual certificates.

## Dashboard

The first page after sign-in. It needs `certificates.view`.

![The Dashboard with the request pipeline and certificate validity](https://raw.githubusercontent.com/wiki/Qertum/qertum/v1.3.0/images/dashboard.png)

From top to bottom:

- **Attention required** lists things that need a person: requests that have waited too long for approval, failed issuance, failed webhook deliveries, an overdue backup or restore check, and a newer Qertum release when the [update check](/Qertum/qertum/wiki/v1.3.0/Configuration-Reference#update-check) is on. When there is nothing, it says **All clear** with the time it checked. The thresholds are set in [Settings](/Qertum/qertum/wiki/v1.3.0/Web-UI-Settings#system).
- **Request pipeline** counts requests as a funnel: total, pending, approved (approved and waiting to be issued), issued, deployed and denied. **Deployed** counts the issued, unexpired certificates that the endpoint probe saw being served or that an installation agent reported; an issuance address or a download does not count. It is part of the issued count, which keeps its meaning, and opens the [deployment map](/Qertum/qertum/wiki/v1.3.0/Web-UI-Managing-Certificates#deployment-map). Below it, **N renewals not yet seen deployed** counts issued renewals of deployed certificates that nobody has seen installed yet; it opens the notices.
- **Certificate validity** shows how the issued certificates divide into valid, expiring soon, expired and revoked, as one bar plus four tiles. "Expiring soon" uses the threshold from [Settings](/Qertum/qertum/wiki/v1.3.0/Web-UI-Settings#issuance), 30 days by default.
- **Latest activity** lists the most recent requests with their status and validity, with a link to all requests.

The dashboard only reads; nothing on it changes anything.

## Notices

**Notices** raises a warning for a certificate before it becomes a problem:

- **Expiring**: the certificate is close to its end date.
- **Stalled**: a renewal is waiting for approval and has been for too long.
- **Failed**: a renewal was attempted and failed.
- **Not deployed**: a certificate was seen deployed, its renewal is issued, but nobody has seen the renewal deployed, and the old certificate expires within 7 days (`Notices__RenewalNotDeployedDays`). It closes when the probe sees the renewal served or an agent reports it. Renewals of certificates that were never seen deployed raise nothing, so installations without probes or agents get no such notices.

![The Expiry Notices page with Open, Resolved and All views](https://raw.githubusercontent.com/wiki/Qertum/qertum/v1.3.0/images/notices.png)

The page has three views: **Open**, **Resolved** and **All**. A notice closes by itself when the situation ends, for example when the renewal is issued, so there is nothing to dismiss by hand. Each notice shows the certificate, what is wrong, since when, and the **owner team and contact** recorded on the certificate. Filling those in on the certificate page, see [Managing Certificates](/Qertum/qertum/wiki/v1.3.0/Web-UI-Managing-Certificates#recorded-facts), is what turns a notice into "ask this person".

Notices are produced by a background job that runs on an interval, so a new one is not instant. They need `certificates.view`, and notices about the same events can also be delivered to other systems through [notifications](/Qertum/qertum/wiki/v1.3.0/Web-UI-Notifications-and-ACME-Orders#notifications).

## See also

- [Approving Requests](/Qertum/qertum/wiki/v1.3.0/Web-UI-Approving-Requests) for the pending list the dashboard points to.
- [Settings](/Qertum/qertum/wiki/v1.3.0/Web-UI-Settings) for expiry thresholds and automatic renewal.
