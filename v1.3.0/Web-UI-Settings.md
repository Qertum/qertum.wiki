> Documentation for Qertum **1.3.0**. [Latest documentation](/Qertum/qertum/wiki/Home) · [All versions](/Qertum/qertum/wiki/Versions)

# Settings

Part of [Using the Web UI](/Qertum/qertum/wiki/v1.3.0/Using-the-Web-UI). **Settings** ("CA Settings") controls how the CA identifies itself, issues, renews and revokes certificates, and which enrolment protocols it accepts. It needs `settings.edit`; a few switches need the `admin` role or `policies.publish`, as noted below.

![The Issuance tab of CA Settings with validity, expiry threshold and the PQC enforcement stage](https://raw.githubusercontent.com/wiki/Qertum/qertum/v1.3.0/images/settings-issuance.png)

The page is split into tabs. **Changes on every tab are kept until you press Save settings**, which applies them all at once. Webhook destinations moved to the Webhook tab of [Notifications](/Qertum/qertum/wiki/v1.3.0/Web-UI-Notifications-and-ACME-Orders#webhook-deliveries).

## Authority

The CA's own identity.

- **CA certificate** (read-only): subject, algorithm and validity, with **PEM**, **DER** and **PKCS#7** downloads.
- **Organisation** details (organisation, unit, country, state, locality). These are embedded in the subject of every certificate Qertum issues.

## Issuance

- **Validity period (days)**: the default lifetime for new leaf certificates, 365 unless you change it. A [template](/Qertum/qertum/wiki/v1.3.0/Web-UI-Templates-and-Policies#templates) can override it.
- **Expiring soon threshold (days)**: how close to expiry a certificate must be to be flagged on the [Dashboard](/Qertum/qertum/wiki/v1.3.0/Web-UI-Dashboard-and-Notices) and to be picked up for automatic renewal. Default 30.
- **PQC enforcement stage (CA default)**: *Off*, *Observe*, *Warn*, *Pilot* or *Enforce*. Qertum is post-quantum-first, so the default is **Enforce**, which refuses classical RSA and ECDSA keys. The page links to a preview of what each stage would do to your live certificates. See [Post-Quantum](/Qertum/qertum/wiki/v1.3.0/Web-UI-Post-Quantum). Changing the stage needs the `admin` role.
- **Issuer strength (post-quantum security level)**: *Off*, *Warn* (the default) or *Enforce*. A certificate or an intermediate CA whose post-quantum key claims a higher NIST security level than the CA key that signs it is allowed with a warning (*Warn*) or refused (*Enforce*). See [Post-Quantum](/Qertum/qertum/wiki/v1.3.0/Web-UI-Post-Quantum#issuer-strength). Loosening it asks for confirmation, and changing it needs the `admin` role.
- **When a CA certificate is revoked**: *HardStop* (the default) or *Retire*. Either way the revoked CA stops issuing at once, stops being the default and keeps answering CRL and OCSP. *HardStop* also retires every CA below it, so when no CA that can sign is left the CA reports itself not initialized until the revoked CA is renewed with a new key under the same name (a root from its certificate page, see [Renewing](/Qertum/qertum/wiki/v1.3.0/Web-UI-Managing-Certificates#renewing); an intermediate with **Renew** on the Issuers page, see [Issuers and Trust](/Qertum/qertum/wiki/v1.3.0/Web-UI-Issuers-and-Trust#intermediates)) or an administrator creates or imports a new root in onboarding. *Retire* leaves the rest of the hierarchy as it is. Only an administrator can change it, and moving to *Retire* asks first. See [Issuer Compromise Recovery](/Qertum/qertum/wiki/v1.3.0/Issuer-Compromise-Recovery).

![The Issuance tab scrolled to the CA approval, issuer strength and revoked-CA settings](https://raw.githubusercontent.com/wiki/Qertum/qertum/v1.3.0/images/settings-revoked-issuer.png)

- Further switches on this tab govern the CA approval requirement for certificates that can sign other certificates, and two-person approval, see [Access and Approvals](/Qertum/qertum/wiki/v1.3.0/Web-UI-Access-and-Approvals#two-person-approval).
- **Check for new Qertum releases**: *off* (the default) or *on*. When on, Qertum asks the release feed on GitHub about once a day whether a newer release exists, without sending any identifier of your installation, and shows the answer on the About page and in the Attention panel. It never downloads or installs anything. Leave it off on an air-gapped installation. Only an administrator can change it, and each change is audited. See [Configuration Reference](/Qertum/qertum/wiki/v1.3.0/Configuration-Reference#update-check).

## Renewal

- **Automatically revoke the source certificate when a renewal request is approved**: off by default, which leaves the old certificate valid until it expires, so a rollout can overlap. Turn it on to queue revocation of the old certificate as *superseded* when the renewal is approved, including ACME and EST automatic approval. It never applies to the root CA certificate: renewing the root retires the old one instead, which keeps what it signed valid.
- **Enable automatic renewal scheduling**: when on, a background job periodically looks for issued certificates nearing expiry and files renewal requests for them.
- **Days before expiry to trigger** sets the maximum lead time. Leaving it blank uses the dashboard’s **Expiring soon** threshold (30 days by default). Automatic renewal waits until at least halfway through the actual validity period. With the default settings, a six-day certificate first qualifies after three days and a 45-day certificate after 22 days and 12 hours. The next scheduled check files the request if the certificate is still valid.

After an upgrade, the next check applies this limit to existing certificates. No settings or database migration is needed. Existing renewal requests, dashboard warnings and ACME renewal information are unchanged. Certificates managed by ACME are left alone (their clients renew themselves), and certificates that already have a renewal in flight are skipped.

## Revocation

- **CRL distribution point URL** and **OCSP responder URL**: public addresses embedded in every certificate issued from then on, so clients know where to check. Leave blank to omit them. The CRL is always at `/crl` and OCSP at `/ocsp` on the API.
- **Public base URL**: how clients reach the API; set it so certificates from intermediates carry a link to fetch the intermediate.
- **CRL validity period (hours)**: how long a CRL stays valid before it is regenerated; default 24. Shorter means faster propagation and more fetching.
- **Delta CRL**: publish small incremental CRLs between full ones, recommended once you sign with ML-DSA, where a full CRL is large. **Reset delta CRL base now** starts a new base.

## ACME

- **Automatically approve ACME orders after successful domain validation**: off by default, so ACME orders land in **Pending** for a person. Turn it on for hands-off enrolment by clients that prove control of every name with an http-01 or dns-01 challenge. A link goes to the [ACME orders](/Qertum/qertum/wiki/v1.3.0/Web-UI-Notifications-and-ACME-Orders#acme-orders) page.
- **Issuance template**: the template every ACME order is filed under, so the policy linked to it governs ACME issuance. Changing it needs `policies.publish`.
- **Allowed http-01 challenge networks**: the address ranges the CA may connect to when validating an http-01 challenge. The list is exclusive, so with none listed every http-01 challenge fails (dns-01 is unaffected). The page warns what a private range means: an ACME client can name any host in it and have the CA fetch from it. Keep the list as small as your network allows.
  Public catch-alls such as `0.0.0.0/0` and `::/0` do not permit internal targets. Add a specific internal range
  (for example `10.1.0.0/16` or `fd00:1234::/32`) only when that access is intended. Link-local and metadata
  addresses are always blocked.
- **External account binding**: require it, and **Issue credential** to create keys clients register with. The key is shown once.

Remember that [ACME must never sit behind a TLS-terminating proxy](/Qertum/qertum/wiki/v1.3.0/TLS-and-Reverse-Proxy).

## EST

Only in the multi-container deployment, which includes EST.

- **Automatically approve EST enrolment requests**: off by default; independent of the ACME switch.
- **Record the enrolling device's address**: *on* (the default) or *off*. When on, each EST enrolment records the IP address the request came from (the device or its NAT) with the certificate, so you can see where it went. The address can belong to a person's device. Turning it off records nothing further; addresses already recorded stay until the retention period removes them. Only an administrator can change it; each change is audited (`EstPeerRecordingChanged`). Same as `qca est peer-recording set on|off`.
- **Issuance template**: as for ACME.
- **Enrolment credentials**: username and password pairs EST clients authenticate with. **Issue credential** creates one (the password is shown once); a credential can be disabled to block further enrolments without affecting certificates already issued.

Certificate-based re-enrolment accepts only an active certificate issued through EST with the **TLS client
authentication** purpose (`1.3.6.1.5.5.7.3.2`) and **DigitalSignature** key usage. Create a dedicated template with
those values and any required DNS SAN types, then select it as the EST issuance template. The default **WebServer**
template has server authentication only; certificates issued with it must use credentials at `/simpleenroll` again.
CA certificates, certificates from other workflows and certificates pending revocation cannot authenticate re-enrolment.

## Probing

The endpoint probe: off by default. When on, the CA makes outbound TLS connections to the names in its issued certificates and records which certificate each endpoint actually serves (this one, an older one, or another), so you can see where an old certificate is still in use. Everything on this tab is visible to `settings.edit` holders and changed only by an administrator, with its own **Save probe settings** button (the general Save does not change it). Each change is audited with the old and new lists (`ProbeSettingsChanged`); the webhook event carries only the counts. With step-up enabled, saving needs a recent second factor; no second administrator is needed. Same as `qca probe settings set`.

- **Probing**: *on* or *off*.
- **Networks the probe may connect to**: one CIDR or address per line, at most 50. With none listed nothing is probed. A private, loopback or shared range needs its own entry (`0.0.0.0/0` does not include it); link-local addresses are never probed.
- **Names to probe**: names or suffixes such as `.corp.example`, one per line. Empty means every name whose address is in an allowed network.
- **Ports**: 1 to 10 ports; default 443.

A certificate's owner can opt it out on its page (never probe).

## System

- **Secret storage**: shows the current provider (the local file key by default) and offers **Migrate to** a local TPM, when one is passed through to the container. Qertum unseals the wrapping key into process memory; the sealed blob needs its original TPM, so a backup restored onto other hardware cannot decrypt the CA key. Migrate back before moving host. See [Backup and Restore](/Qertum/qertum/wiki/v1.3.0/Backup-and-Restore#tpm-sealed-keys-and-moving-hardware).
- **Dashboard attention**: the thresholds behind *Attention required*: how old a pending approval may get, how many days of failures to show, and how old a backup or a verified restore may be.
- **Backup and recovery** (read-only): when the backup script last reported a backup and a restore.

## See also

- [Access and Approvals](/Qertum/qertum/wiki/v1.3.0/Web-UI-Access-and-Approvals) for roles and the approval requirement.
- [Configuration Reference](/Qertum/qertum/wiki/v1.3.0/Configuration-Reference) for the environment variables behind these screens.
