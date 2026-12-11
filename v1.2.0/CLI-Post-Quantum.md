> Documentation for Qertum **1.2.0**. [Latest documentation](/Qertum/qertum/wiki/Home) · [All versions](/Qertum/qertum/wiki/Versions)

# CLI: Post-Quantum

`qca pqc` controls how the CA treats requests with a classical (RSA or ECDSA) key while you move to post-quantum keys. The web UI counterpart, with the background, is [Post-Quantum](/Qertum/qertum/wiki/v1.2.0/Web-UI-Post-Quantum).

## The stage

| Stage | A request with a classical key |
|---|---|
| `Off` | is allowed silently |
| `Observe` | is allowed; an event is recorded |
| `Warn` | is allowed; the requester is warned |
| `Pilot` | is refused, except renewals |
| `Enforce` | is refused |

| Command | What it does | Needs |
|---|---|---|
| `qca pqc stage show` | The CA default stage | `settings.edit` or admin |
| `qca pqc stage set <stage>` | Set the CA default | admin |
| `qca pqc stage template <template-id> --stage <stage>\|--clear` | Override the stage for one template, or follow the default again | admin |
| `qca pqc report [--proposed-stage <stage>] [--template <key>] [--days N]` | What a stage would do to live certificates and in-flight requests, per template: compliant, allowed, warned, refused, covered by an exception. Read-only | `certificates.view` (`settings.edit` for the observed block) |

```bash
qca pqc report --proposed-stage Enforce --template WebServer
qca pqc stage template <template-id> --stage Pilot
```

## Exceptions

An exception lets one DNS name or suffix on one template keep a classical key for a limited time: a Pilot or Enforce refusal becomes a warning. Requests are re-evaluated against current exceptions at approval and issuance.

| Command | What it does | Needs |
|---|---|---|
| `qca pqc exceptions list [--all]` | Active exceptions, soonest expiry first; `--all` adds expired and revoked | admin |
| `qca pqc exceptions create --template --name --family rsa\|ecdsa --days N --reason` | Grant one (1 to 3650 days, capped by the server) | admin |
| `qca pqc exceptions revoke <id>` | End it at once; it cannot be restored | admin |

```bash
qca pqc exceptions create --template WebServer --name legacy.example.com --family rsa --days 90 --reason "Vendor appliance cannot do ML-DSA yet"
```

## Algorithms

`qca requests create --algorithm` takes the post-quantum algorithms too: ML-DSA, SLH-DSA, ML-KEM, hybrid pairs (`HYBRID-ECDSA-P256`: a classical and a post-quantum certificate issued together), composite signatures (`MLDSA65-ECDSA-P256-SHA512`: one certificate, both halves must verify) and signing + encryption pairs (`PAIR-ML-DSA-65-ML-KEM-768`). `qca cert download-cert --pqc` fetches the second certificate of a pair. `qca ca strength` keeps a certificate from claiming a higher level than its issuer ([CLI: Issuers and Trust](/Qertum/qertum/wiki/v1.2.0/CLI-Issuers-and-Trust#ca-settings-and-crl)).
