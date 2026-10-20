> Documentation for the image tag **alpha-02**. See [Versions](Versions) for the documentation of a release.

# Using the Web UI

The web UI is the everyday way to request, approve, download and revoke certificates, and the place administrators set up templates, policies and issuers. It is served by the `webfrontend` service, by default on port 8080: `http://<QERTUM_HOST>:8080`.

## Signing in

Sign in with a user of your identity provider. The built-in provider seeds an `admin` user on first run; its first login forces a password change. See [Single Container](Single-Container#first-login-and-onboarding).

![The Qertum sign-in page with a username and password field](https://raw.githubusercontent.com/wiki/Qertum/qertum/images/sign-in.png)

Which menu entries you see depends on the permissions your roles hold. An entry you cannot use is hidden rather than greyed out.

| Permission | Lets you |
|---|---|
| `certificates.view` | See requests, certificates, notices, policies and issuers |
| `certificates.create` | File and renew certificate requests |
| `certificates.manage` | Approve, reject, revoke, edit and delete requests |
| `certificates.ca` | Request and approve certificates that can sign other certificates (such as a subordinate CA) |
| `settings.edit` | Change settings, templates, policies, webhooks, ACME and EST credentials |
| `policies.publish` | Put an issuance policy into force |
| `admin` role | Roles, issuers, PQC exceptions, the audit log and the CA key operations |

The **My access** page lists your roles and every permission, marked granted or not. Look there first when a button is missing. Administrators grant permissions to roles on the **Roles** page.

## Requesting a certificate

1. Open **New Request**.
2. Choose a template (certificate type), enter the common name and any subject alternative names, and pick a key algorithm and validity. The issuance policy decides what is allowed.

![The first step of the New Request wizard, asking what the certificate is for](https://raw.githubusercontent.com/wiki/Qertum/qertum/images/new-request-purpose.png)

The wizard asks what the certificate is for, who holds the private key (Qertum, or your ACME client), and then the names:

![The Names step with a common name and two DNS names filled in](https://raw.githubusercontent.com/wiki/Qertum/qertum/images/new-request-names.png)
3. Submit. The request is created as **Pending** and waits for someone with `certificates.manage` to approve it.

The last step shows what will be requested and whether the issuance policy would accept it, before anything is queued:

![The Review step listing template, names, algorithm, validity and the policy verdict, with a Queue request button](https://raw.githubusercontent.com/wiki/Qertum/qertum/images/new-request-review.png)

A request is never issued without that approval, except through the ACME and EST auto-approve settings and auto-renewal. You are always recorded as the requester; the name cannot be set by hand.

## Approving and tracking

- **Pending** lists requests waiting for a decision, and the menu shows how many. Open one, then approve or reject it.
- Approving starts issuance in the background. Issuance usually takes a moment; the request moves from Approved through Processing to **Issued**.
- **All Requests** lists every request and can be filtered by status. **Denied** lists the rejected ones.

![The Certificate Requests list filtered to Pending](https://raw.githubusercontent.com/wiki/Qertum/qertum/images/pending-requests.png)

![A pending request with its properties and timeline](https://raw.githubusercontent.com/wiki/Qertum/qertum/images/request-detail.png)
- A request's page shows its history: who requested, approved, issued, renewed or revoked it, plus webhook deliveries and ACME order history.

## Working with issued certificates

Under **All Certificates**, **Expired** and **Revoked**, open a certificate to:

- **Download** it as PEM, CRT, CER (DER), PKCS#7 or PKCS#12. The formats offered depend on the key algorithm. A paired request (hybrid, or signing plus encryption) has a second certificate you download separately.
- **Download the private key or a PFX**, only where Qertum generated the key, and only for the owner or an administrator. Every download is audited.
- **Renew**, which files a new request copying the name, type, algorithm, names and validity.
- **Revoke** with a reason. The certificate then appears in the CRL and the OCSP responder answers it as revoked.
- Record **metadata** (owner team, contact, purpose, target system, ticket, compatibility note) and add **notes**.

![An issued certificate showing its validity, issuer and timeline](https://raw.githubusercontent.com/wiki/Qertum/qertum/images/certificate-detail.png)

![The All Certificates list with validity filters](https://raw.githubusercontent.com/wiki/Qertum/qertum/images/all-certificates.png)

A revoked certificate stops being refused only for clients that check revocation.

## Overview pages

The **Dashboard** summarises requests by status and what needs attention. **Notices** lists certificates close to expiry and renewals that stalled or failed. **PQC migration** reports how much of the inventory uses post-quantum or hybrid algorithms.

![The Dashboard with the request pipeline and certificate validity](https://raw.githubusercontent.com/wiki/Qertum/qertum/images/dashboard.png)

## Administration

| Page | Needs | What it does |
|---|---|---|
| **Settings** | `settings.edit` | CA-wide settings |
| **Templates** | `settings.edit` | Certificate types and their linked issuer and policy |
| **Policies** | `certificates.view` to read; `settings.edit` to edit; `policies.publish` to enforce | Issuance rules: edit a draft, then publish it |
| **Issuers** | `admin` role | Root and intermediate CAs, rollover, default issuer |
| **Roles** | `admin` role | Which permissions each role holds |
| **PQC exceptions** | `admin` role | Time-limited exceptions to post-quantum enforcement |
| **Webhooks** | `settings.edit` | Event subscriptions and allowed destinations |
| **ACME orders** | `settings.edit` | ACME orders, and why a stuck one is stuck |
| **Approvals** | signed-in users | Sign-off requests when two-person approval is switched on |
| **Audit Log** | `admin` role | Every important change, newest first |

![The Issuing CAs page listing the root with its status, algorithm and downloads](https://raw.githubusercontent.com/wiki/Qertum/qertum/images/issuers.png)

![The Roles and Permissions matrix](https://raw.githubusercontent.com/wiki/Qertum/qertum/images/roles.png)

![The Audit Log with action filters and recent entries](https://raw.githubusercontent.com/wiki/Qertum/qertum/images/audit-log.png)

## See also

- [Using the CLI](Using-the-CLI) for the same operations from a terminal or a script.
- [Using the REST API](Using-the-REST-API) for integrating with other systems.
