> Documentation for the image tag **1.3.0**. See [Versions](Versions) for the documentation of a release.

# Release roadmap

This page describes plans, not commitments. Scope and dates can change as work is designed, tested, or reprioritised. Security fixes can be released separately. A version ships only when its release checks pass.

The roadmap is a snapshot as of 14 December 2026. For the current plan, see the [latest roadmap](https://github.com/Qertum/qertum/wiki/Roadmap); older release documentation contains the plan as it stood at that release.

We aim to try smaller minor releases roughly every four weeks. The planning target for 1.3.0 is an existing target and may change. Later versions are ordered plans without committed dates. A large item may take more than one release.

Status: 🟢 **Released** links to the release and its notes; 🟡 **In progress** marks the release being worked on now. An intermediate release, such as a patch release, appears here once it is decided; the next minor or major release stays in progress alongside it.

| Version | Status | Released | Planning target | Planned work |
|---|---|---|---|---|
| [1.0.0](https://github.com/Qertum/qertum/releases/tag/1.0.0) | 🟢 Released | 11 November 2026 | | First stable release. |
| [1.1.0](https://github.com/Qertum/qertum/releases/tag/1.1.0) | 🟢 Released | 7 December 2026 | 23 December 2026 | Move to .NET 11; email notifications for every event that webhooks deliver; native `qca` command-line binaries; avoid redundant release CI runs. |
| [1.2.0](https://github.com/Qertum/qertum/releases/tag/1.2.0) | 🟢 Released | 11 December 2026 | 3 February 2027 | Track observed certificate deployments and show their locations; Prometheus metrics; Slack notifications; compliance follow-ups including accessibility and personal-data handling. |
| [1.3.0](https://github.com/Qertum/qertum/releases/tag/1.3.0) | 🟢 Released | 26 December 2026 | 17 March 2027 | Reliable releases: a release process that rides out outages of outside services, a fast path for security fixes, and release signatures that do not depend on a public transparency log; signed build provenance for the images. Prevent premature automatic renewal of short-lived certificates. Review Qertum’s own cryptography, measure negotiated TLS key exchange and test ML-DSA-65 token interoperability. |
| 1.4.0 | 🟡 In progress | | To be scheduled | `qca` as a long-running agent that reports where certificates are deployed from networks Qertum cannot reach, over outbound HTTPS only; notices for revoked or expired certificates that are still served. Allow time for deployment reports to arrive before warning that a renewed certificate is missing. Add ML-DSA token validation, signing and rotation, migrate identity grant protection away from RSA and verify hybrid TLS configurations. |
| 1.5.0 | Planned | | To be scheduled | Import certificates and revocation state from an existing CA; ACME profiles; administrator email and password recovery. Enforce post-quantum trust chains and enrollment authentication, address vulnerable key and backup protection, add post-quantum release verification and test the complete deployment profile. |
| 1.6.0 | Planned | | To be scheduled | Stronger minimums for RSA and ECDSA keys; VEX statements for scanner findings that do not affect Qertum. Check composite ML-DSA compatibility against RFC 10073. Optional explanations and incident reports for `qca doctor` findings. A native `qca` for macOS and command-line download instructions for every platform. Read-only Model Context Protocol (MCP) tools for certificate inventory and renewal diagnostics through `qca`. Microsoft Teams notifications. |
| 1.7.0 | Planned | | To be scheduled | A local certificate installation agent with deployment verification. Optional Web assistant for certificate operations and onboarding, with local model support. Reference architectures for AWS, Google Cloud, Azure, on-premises, firewalled and air-gapped networks. Offer expiry alerts based on remaining lifetime and a metric counting certificates due for attention. Dedicated AI agent identities, permissions, activity history and ACME enrollment controls. |
| 1.8.0 | Planned | | To be scheduled | Headless operation without the web UI; server database support alongside SQLite; export, review and apply configuration as code; a choice of BouncyCastle or OpenSSL as the engine for key generation and certificate signing, with an optional FIPS mode. Policy impact previews and configuration proposals for human review. |
| 1.9.0 | Planned | | To be scheduled | Delegated OCSP responders and external CRL publication; certificate linting before issuance; early destruction of retired issuer keys and withdrawal of compromised roots from trust bundles. Scheduled investigations of renewal failures, deployment gaps and certificate ownership. |
| 1.10.0 | Planned | | To be scheduled | Audit streaming to security monitoring systems; cryptographic inventory and compliance reports. Evidence-backed compliance summaries and post-quantum migration recommendations. |
| 1.11.0 | Planned | | To be scheduled | Controlled recovery of escrowed encryption keys; managed trust-store rollout and retirement on enrolled machines. |
| 1.12.0 | Planned | | To be scheduled | Windows certificate auto-enrollment. |
| 1.13.0 | Planned | | To be scheduled | CMP certificate enrollment. |
| 1.14.0 | Planned | | To be scheduled | Workload identity integrations, including SPIFFE/SPIRE and Kubernetes; hardware-attested device enrollment, conditional on a concrete device fleet and test hardware. Short-lived workload identities for AI agents through SPIFFE/SPIRE. |
| 1.15.0 | Planned | | To be scheduled | SSH user and host certificate authority. |
| 1.16.0 | Planned | | To be scheduled | Timestamping authority and code-signing service. |
| 1.17.0 | Planned | | To be scheduled | DANE/TLSA publication coordinated with certificate renewal, conditional on a DANE-capable service and an operational DNSSEC-signed zone. |
| 1.18.0 | Planned | | To be scheduled | Private certificate transparency with independent verification, conditional on an operator requirement and an independent monitor or witness. |

## Implementation order and conditional work

Post-quantum protection takes priority across the next three releases. The 1.5.0 target depends on verified support across both deployment layouts. A deployment passes only when every required path has evidence of protection, including external identity providers and TLS proxies.

Email notifications shipped in 1.1.0 and Slack in 1.2.0. Microsoft Teams is planned for 1.6.0. Email lays the shared groundwork: any event that a webhook can deliver today, and any event added later, can be subscribed to on any channel, so later channels reuse the same subscriptions and event coverage.

The installation agent follows deployment tracking: authenticated deployment acknowledgements shipped in 1.2.0, the reporting agent follows in 1.4.0, then local installation and verification in 1.7.0. The first agent targets one service and operating system, selected during design.

Managed trust-store retirement in 1.11.0 follows authoritative compromised-root withdrawal in 1.9.0. A withdrawn root must not return through a stale bundle or automatic rollback. Earlier installation-agent work may provide reusable client enrollment, but trust-store rollout does not require the same agent.

Hardware attestation, DANE/TLSA and private transparency remain conditional despite their milestone assignments. If their deployment requirements are unmet at release planning, move them to a later milestone before releasing. Hardware attestation additionally requires a documented evidence format and trust source; a workload identity integration that chooses to consume attestation must follow its verification within the milestone. Other workload identity integrations can ship independently.

DANE/TLSA can reuse earlier deployment reporting and installation capabilities; publishing ACME challenge TXT records is not a prerequisite. Private transparency builds on existing issuance and audit behavior, but does not depend on SIEM streaming or Merkle Tree Certificate support. Related integrations do not become mandatory dependencies merely because they share a release.

## Major releases and upgrades

We plan to review the need for a 2.0.0 release six to nine months after 1.0.0. A major release is appropriate when a necessary compatibility change cannot reasonably be made within the existing major version. No 2.0.0 scope or date is committed.

Customers may skip minor releases. Before a major release, we intend to test a direct upgrade from 1.0.0 with representative data and both deployment layouts, and publish the migration steps, backup and restore instructions, and rollback limits. See [Upgrading](Upgrading) for the currently supported upgrade procedure.
