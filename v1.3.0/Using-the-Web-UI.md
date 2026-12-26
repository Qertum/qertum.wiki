> Documentation for Qertum **1.3.0**. [Latest documentation](/Qertum/qertum/wiki/Home) · [All versions](/Qertum/qertum/wiki/Versions)

# Using the Web UI

The signed-in sidebar shows the server version. Select it to open About, which shows the build revision and current release notes without requiring internet access. When an administrator has turned on the [update check](/Qertum/qertum/wiki/v1.3.0/Configuration-Reference#update-check), About also says whether a newer release exists.

The web UI is where people request, approve, download and revoke certificates, and where administrators run the CA: templates, policies, issuers, settings, roles and the audit log. It is served by the `webfrontend` service, by default on port 8080: `http://<QERTUM_HOST>:8080`.

This page is the map. Each area has its own page with what you can do there, what the screens show, and what happens when you press the buttons, so you can get a feel for Qertum without installing it.

## Signing in

You sign in with a user of your identity provider. The built-in provider seeds an `admin` user on first run; see [Single Container](/Qertum/qertum/wiki/v1.3.0/Single-Container#first-login-and-onboarding). Signing in sends you to the identity provider's page and back.

![The Qertum sign-in page with a username and password field](https://raw.githubusercontent.com/wiki/Qertum/qertum/v1.3.0/images/sign-in.png)

An administrator signing in to an empty CA lands on the **CA setup** page, which offers to create the root CA. See [Issuers and Trust](/Qertum/qertum/wiki/v1.3.0/Web-UI-Issuers-and-Trust#setting-up-the-first-ca).

## The layout

A sidebar on the left lists the pages, grouped as **Requests**, **Certificates** and **System**. The top bar has a **New request** shortcut and your user menu with **Profile**, **Change password**, **My access** and **Sign out**. Entries you are not allowed to use are not shown, so two people can see quite different menus.

| Permission | Lets you |
|---|---|
| `certificates.view` | See requests, certificates, notices, templates, policies and issuers |
| `certificates.create` | File and renew certificate requests |
| `certificates.manage` | Approve, reject, revoke, edit and delete requests |
| `certificates.ca` | Request and approve certificates that can sign other certificates, such as a subordinate CA, renew the root and revoke a CA certificate |
| `deployments.report` | Report that a certificate you own is installed at a name and address; for installation agents (REST and `qca` only) |
| `settings.edit` | Change settings, templates, policy drafts, webhooks, ACME and EST credentials |
| `policies.publish` | Put an issuance policy into force |
| `admin` role | Roles, issuers, PQC exceptions, the audit log and the CA key operations |

**My access** lists your roles and every permission, marked granted or not. Look there first when a button is missing. Details are in [Access and Approvals](/Qertum/qertum/wiki/v1.3.0/Web-UI-Access-and-Approvals).

## Where to find things

| I want to... | Page |
|---|---|
| See what needs attention, and expiry warnings | [Dashboard and Notices](/Qertum/qertum/wiki/v1.3.0/Web-UI-Dashboard-and-Notices) |
| Ask for a certificate, or enrol an ACME client | [Requesting Certificates](/Qertum/qertum/wiki/v1.3.0/Web-UI-Requesting-Certificates) |
| Approve or reject what is waiting | [Approving Requests](/Qertum/qertum/wiki/v1.3.0/Web-UI-Approving-Requests) |
| Download, renew, revoke or annotate a certificate | [Managing Certificates](/Qertum/qertum/wiki/v1.3.0/Web-UI-Managing-Certificates) |
| See on a world map where certificates are deployed | [Managing Certificates](/Qertum/qertum/wiki/v1.3.0/Web-UI-Managing-Certificates#deployment-map) |
| Revoke or renew many certificates at once | [Managing Certificates](/Qertum/qertum/wiki/v1.3.0/Web-UI-Managing-Certificates#bulk-actions) |
| Define certificate types and the rules they must obey | [Templates and Policies](/Qertum/qertum/wiki/v1.3.0/Web-UI-Templates-and-Policies) |
| Set up or roll over the CA, export the trust bundle | [Issuers and Trust](/Qertum/qertum/wiki/v1.3.0/Web-UI-Issuers-and-Trust) |
| Change how the CA behaves | [Settings](/Qertum/qertum/wiki/v1.3.0/Web-UI-Settings) |
| Decide who may do what, or require a second approver | [Access and Approvals](/Qertum/qertum/wiki/v1.3.0/Web-UI-Access-and-Approvals) |
| Plan the move to post-quantum keys | [Post-Quantum](/Qertum/qertum/wiki/v1.3.0/Web-UI-Post-Quantum) |
| Send events to other systems, or debug an ACME client | [Notifications and ACME Orders](/Qertum/qertum/wiki/v1.3.0/Web-UI-Notifications-and-ACME-Orders) |
| Find out who did what | [Audit Log](/Qertum/qertum/wiki/v1.3.0/Web-UI-Audit-Log) |

## A typical day

1. A colleague files a request, or an ACME client does.
2. The **Dashboard** shows it under pending. You open **Pending**, read the details, and approve or reject.
3. Approval starts issuance in the background; within moments the certificate is **Issued** and the requester can download it.
4. Weeks later the **Notices** page warns that it is nearing expiry, and the owner recorded on the certificate is the person to ask.
5. A renewal is filed (by hand, or automatically if you switched that on) and goes through the same approval.
6. If a key leaks, you open the certificate and **Revoke** it with a reason; the CRL and the OCSP responder reflect it.

Everything above can also be done from a script: see [Using the CLI](/Qertum/qertum/wiki/v1.3.0/Using-the-CLI) and [Using the REST API](/Qertum/qertum/wiki/v1.3.0/Using-the-REST-API).
