> Documentation for Qertum **1.0.0-rc7**. [Latest documentation](/Qertum/qertum/wiki/Home) · [All versions](/Qertum/qertum/wiki/Versions)

# Templates and Policies

Part of [Using the Web UI](/Qertum/qertum/wiki/v1.0.0-rc7/Using-the-Web-UI). Two pages shape what Qertum will issue:

- A **template** describes a *kind* of certificate: its key usages, extended key usages and name types.
- An **issuance policy** is a set of *rules* that a template's requests must obey: which names, which key algorithms, how long.

They are separate on purpose. Templates are edited by people with `settings.edit`; putting a policy into force needs the separate `policies.publish` permission, so authoring rules and enforcing them can belong to different people.

## Templates

Open **Templates** (shown in the menu to people with `settings.edit`).

![The Templates page listing the five built-in templates](https://raw.githubusercontent.com/wiki/Qertum/qertum/v1.0.0-rc7/images/templates.png)

Qertum ships five built-in templates:

| Template | Key usages | Extended key usages | Name types |
|---|---|---|---|
| **Web Server (TLS)** | Digital signature, key encipherment | Server authentication | DNS, IP |
| **Client Authentication** | Digital signature | Client authentication | email, UPN |
| **S/MIME Email** | Digital signature, non-repudiation, key encipherment | Email protection | email (required) |
| **Code Signing** | Digital signature | Code signing | none |
| **Subordinate CA** | Certificate signing, CRL signing, digital signature | none | none (sets CA:TRUE) |

Each row has an **Edit** button. **New Template** adds your own, for example "internal service certificates, 30 days".

### The template editor

A four-step form:

![The first step of the template editor asking for name, type key, description and validity](https://raw.githubusercontent.com/wiki/Qertum/qertum/v1.0.0-rc7/images/template-editor.png)

1. **Basic info**: a display name (shown in the request wizard), a **type key** (a machine identifier stored on every request; letters, digits, hyphens and underscores, and it cannot be changed after creation), a description, and an optional **validity** in days that overrides the CA-wide default.
2. **Key usage**: which key usages the certificate carries.
3. **Extended key usage**: what the certificate may be used for, including custom OIDs. A custom OID is written in dotted form (for example `1.3.6.1.5.5.7.3.1`); saving refuses one that is not, or one listed twice.
4. **SANs and save**: which kinds of names the certificate may contain, then save.

Besides those, a template can be tied to a **governing policy**, to a specific **issuer** ("signed by", otherwise the default issuer signs), and to its own [post-quantum stage](/Qertum/qertum/wiki/v1.0.0-rc7/Web-UI-Post-Quantum) that overrides the CA default. Linking a policy needs `policies.publish`, and changing the stage needs the `admin` role. The templates used by ACME and EST are chosen in [Settings](/Qertum/qertum/wiki/v1.0.0-rc7/Web-UI-Settings#acme).

The five are marked *built-in*.

## Policies

Open **Policies** (needs `certificates.view` to read).

![The Policies page before any policy exists, explaining that a template issues whatever is asked without one](https://raw.githubusercontent.com/wiki/Qertum/qertum/v1.0.0-rc7/images/policies.png)

Without a policy, a template issues whatever it is asked, within its own shape. A policy narrows that. The page says exactly this when none exists.

### What a policy can say

A policy holds rules; any rule left out is unrestricted:

- **Allowed DNS suffixes** and **allowed IP ranges**: names and addresses a certificate may cover.
- **Allowed email domains** and **allowed UPN suffixes**: the part after `@` of the email and user principal name entries a certificate may carry (that domain or below it). A client-authentication certificate with someone else's UPN signs in as them (smart-card logon, mTLS), so a template that issues UPNs, like the built-in **ClientAuth**, should be linked to a policy that lists your own suffixes.
- **Allowed key algorithms**: for example post-quantum only.
- **Maximum validity** in days.
- **Requester roles**: who may ask for this kind of certificate.
- **Key custody**: either *CA may generate the key*, or *Client-generated key required*. The second means the request must carry a certificate request from the client, so only ACME and EST enrolment can satisfy it; the web wizard, the CLI and the REST API cannot.

### Draft, publish, archive

Policies are versioned. Editing never touches the rules in force:

1. **New Policy** creates a policy with a name and description. It starts with an empty draft and nothing published, so it governs nothing yet.
2. You edit the **draft** and **save** it, or **discard** it to go back to what is published.
3. **Publish** (needs `policies.publish`) turns the draft into a new version that is enforced from now on. Earlier versions stay in the history.
4. A policy only applies to a template that is **linked** to it, on the template editor. Publishing a policy that no template uses changes nothing, and ACME and EST are governed through the template chosen for them in [Settings](/Qertum/qertum/wiki/v1.0.0-rc7/Web-UI-Settings#acme).

A policy can be **archived** when it is no longer in use (it then takes no new drafts and cannot be published) and unarchived later, and deleted. Tick **Show archived policies** to see them.

The effect of a policy shows up where people work: the wizard's review step says whether a request *would be accepted*, and an approver sees what the policy would refuse. See [Requesting Certificates](/Qertum/qertum/wiki/v1.0.0-rc7/Web-UI-Requesting-Certificates#step-5-review) and [Approving Requests](/Qertum/qertum/wiki/v1.0.0-rc7/Web-UI-Approving-Requests#reading-a-request).

Publishing a policy is one of the sensitive operations that can need step-up authentication and a second administrator; see [Access and Approvals](/Qertum/qertum/wiki/v1.0.0-rc7/Web-UI-Access-and-Approvals#two-person-approval).

## See also

- [Post-Quantum](/Qertum/qertum/wiki/v1.0.0-rc7/Web-UI-Post-Quantum) for the enforcement stage that sits beside policies.
- [Settings](/Qertum/qertum/wiki/v1.0.0-rc7/Web-UI-Settings) for the CA-wide defaults templates inherit.
