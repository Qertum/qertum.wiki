> Documentation for Qertum **1.2.0**. [Latest documentation](/Qertum/qertum/wiki/Home) · [All versions](/Qertum/qertum/wiki/Versions)

# CLI: Issuers and Trust

`qca issuers` manages the CA hierarchy, `qca ca` the CA-wide settings and CRL, and `qca root` an offline root that never touches the server. The web UI counterpart is [Issuers and Trust](/Qertum/qertum/wiki/v1.2.0/Web-UI-Issuers-and-Trust).

## Issuers

| Command | What it does | Needs |
|---|---|---|
| `qca issuers list` | Every issuer, roots first, with kind, key custody, status, validity; `*` marks the default | `certificates.view` |
| `qca issuers show <id>` | One issuer: subject, algorithm, path length, name constraints, an offline issuer's uploaded CRL | `certificates.view` |
| `qca issuers trust-bundle [--format pem\|p7b] [--file]` | The roots of every Active or Retired issuer, de-duplicated | signed in |
| `qca issuers create-intermediate --name --cn [...]` | A new intermediate with a server-generated key: signed at once by an online `--parent`, otherwise written as a request file for an offline root. Name constraints with `--permit-dns`, `--exclude-dns`, `--permit-ip`, `--exclude-ip` | admin |
| `qca issuers request <id> [--file]` | Fetch a pending intermediate's request file again | admin |
| `qca issuers install <id> --cert <pem> --chain <pem>` | Install the certificate the offline root signed and activate the intermediate | admin |
| `qca issuers renew <id> [--validity-days] [--request-file]` | A new key under the same name for an online intermediate; the old one retires once the new one is signed | admin |
| `qca issuers make-default <id>`, `qca issuers retire <id>`, `qca issuers archive <id>`, `qca issuers delete <id>` | Change the default issuer; stop an issuer signing (it keeps answering CRL and OCSP); archive a retired one whose certificates have all expired (deletes its key); delete a pending one. Each asks unless `--yes` | admin |
| `qca issuers upload-crl <id> <file>` | Publish an offline issuer's CRL at `/crl/{issuerId}` | admin |
| `qca issuers export-key <id> --file`, `qca issuers export-pfx <id> --file --pfx-password` | Download an online issuer's private key (PEM, or PKCS#12). Audited; not a safe way to manage a CA key | admin |

Every issuer change and both key exports are on the step-up and two-person approval tables when those are on ([CLI: Requesting and Approving](/Qertum/qertum/wiki/v1.2.0/CLI-Requesting-and-Approving#two-person-approval)).

## Offline root

`qca root` keeps a root CA in a local directory, its key encrypted with a passphrase it prompts for. It needs no server and no sign-in.

```bash
qca root init --dir ./offline-root --cn "Example Root CA" --algorithm ECDSA-P384
# on the server: create the intermediate as a request file
qca issuers create-intermediate --name "Issuing CA 1" --cn "Example Issuing CA 1" --request-file issuing-ca.request.json
# on the offline machine: check what it would sign, confirm, enter the passphrase
qca root sign --dir ./offline-root --request issuing-ca.request.json
# back on the server
qca issuers install <id> --cert issuing-ca.pem --chain issuing-ca.chain.pem
# publish the root's CRL, revoking a serial if needed
qca root crl --dir ./offline-root --revoke 1A2B3C --reason keyCompromise
qca issuers upload-crl <root-issuer-id> ./offline-root/root.crl
```

`root init` refuses a non-empty `--dir`, so an existing root is never overwritten.

## CA settings and CRL

| Command | What it does | Needs |
|---|---|---|
| `qca ca info` | The default issuer's subject, algorithm and validity; warns about an ECDSA root with explicit curve parameters | signed in |
| `qca ca crl reset-base` | Publish a fresh full CRL now and make it the base for delta CRLs | `settings.edit` |
| `qca ca approval show\|set independent\|waived` | Whether a CA-certificate request may be approved by its own requester (`independent` by default) | show: `settings.edit`; set: admin |
| `qca ca strength show\|set Off\|Warn\|Enforce` | Whether a certificate's post-quantum key may claim a higher NIST level than its issuer's | show: `settings.edit`; set: admin |
| `qca ca revoked-issuer show\|set HardStop\|Retire` | What revoking a CA certificate does to the CAs below it | show: `settings.edit`; set: admin |
| `qca ca update-check show\|set on\|off` | The daily check for a newer release (off by default; no identifier is sent, nothing is installed) | show: `settings.edit`; set: admin |

Renewing the root is `qca cert renew <root-request-id>` ([CLI: Managing Certificates](/Qertum/qertum/wiki/v1.2.0/CLI-Managing-Certificates#renewing)): the new key becomes the default once signed, and the old root is retired, never revoked.
