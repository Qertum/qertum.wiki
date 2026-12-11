> Documentation for Qertum **1.2.0**. [Latest documentation](/Qertum/qertum/wiki/Home) · [All versions](/Qertum/qertum/wiki/Versions)

# CLI: Templates and Policies

`qca policies` manages issuance policies: what a template may issue (names, addresses, key algorithms, requester roles, key custody, maximum validity). Templates themselves are edited in the web UI ([Templates and Policies](/Qertum/qertum/wiki/v1.2.0/Web-UI-Templates-and-Policies)); a template's post-quantum stage override is `qca pqc stage template` ([CLI: Post-Quantum](/Qertum/qertum/wiki/v1.2.0/CLI-Post-Quantum)).

A policy is a series of versions: one **draft** you edit, one **published** version in force, older ones **superseded**. Nothing is enforced until a draft is published and the policy is linked to a template (in the template editor).

| Command | What it does | Needs |
|---|---|---|
| `qca policies list` | Every policy: published version, whether a draft exists, linked templates, archived | `certificates.view` |
| `qca policies show <id>` | The published and draft rules side by side | `certificates.view` |
| `qca policies versions <id>` | Every version, newest first | `certificates.view` |
| `qca policies create --name <name> [--description]` | A new policy with an empty draft that enforces nothing | `settings.edit` |
| `qca policies update <id> [--name] [--description]` | Rename or redescribe; rules untouched | `settings.edit` |
| `qca policies draft set <id> [--dns-suffix] [--ip-range] [--email-domain] [--upn-suffix] [--algorithm] [--requester-role] [--key-custody any\|require-client-generated] [--max-validity-days] [--from-json]` | Replace **every** rule of the draft: a rule list you leave out becomes unrestricted | `settings.edit` |
| `qca policies draft discard <id>` | Drop the draft; the published version stays | `settings.edit` |
| `qca policies publish <id> [--yes]` | Show the draft's rules, ask, then put exactly that draft in force | `policies.publish` |
| `qca policies archive <id>`, `qca policies unarchive <id>` | Stop or resume drafts and publishing; archiving is refused while a template links the policy | `settings.edit` |
| `qca policies delete <id>` | Delete a policy that no template links and no request was ever allowed under; otherwise archive it | `settings.edit` |

```bash
qca policies create --name "Web servers" --description "Public TLS names only"
qca policies draft set <id> --dns-suffix example.com --algorithm ECDSA-P256 --algorithm ML-DSA-65 --max-validity-days 90
qca policies show <id>
qca policies publish <id>
```

`publish` sends the draft's version and last-change time, so if someone changes the draft after you read it the publish is refused (409) rather than publishing rules you did not see. It also fails (422) when the maximum validity is below a linked template's default. `policies.publish` is a separate permission from `settings.edit`, so one person can prepare rules and another put them in force; with two-person approval on, publishing also needs a second administrator's approval.

To test a request against the rules without creating it, use `qca requests create … --dry-run` ([CLI: Requesting and Approving](/Qertum/qertum/wiki/v1.2.0/CLI-Requesting-and-Approving)).
