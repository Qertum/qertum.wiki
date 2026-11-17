# Release roadmap

This page describes plans, not commitments. Scope and dates can change as work is designed, tested, or reprioritised. Security fixes can be released separately. A version ships only when its release checks pass.

The roadmap is a snapshot as of 17 November 2026. For the current plan, see the [latest roadmap](https://github.com/Qertum/qertum/wiki/Roadmap); older release documentation contains the plan as it stood at that release.

We aim to try smaller minor releases roughly every four weeks. The first three dates below are existing six-week planning targets and may change as their scope is split and rescheduled. Later versions are ordered plans without committed dates. A large item may take more than one release.

| Version | Planning target | Planned work |
|---|---|---|
| 1.1.0 | 23 December 2026 | Move to .NET 11; email and messaging notifications; compliance follow-ups including accessibility and personal-data handling; avoid redundant release CI runs. |
| 1.2.0 | 3 February 2027 | Track observed certificate deployments and show their locations; headless operation; Prometheus metrics. |
| 1.3.0 | 17 March 2027 | Import certificates and revocation state from an existing CA; ACME profiles; image software inventory and build provenance. |
| 1.4.0 | To be scheduled | Server database support alongside SQLite; export, review and apply configuration as code. |
| 1.5.0 | To be scheduled | Delegated OCSP responders and external CRL publication; certificate linting before issuance. |
| 1.6.0 | To be scheduled | Audit streaming to security monitoring systems; cryptographic inventory and compliance reports. |
| 1.7.0 | To be scheduled | Controlled recovery of escrowed encryption keys. |
| 1.8.0 | To be scheduled | Windows certificate auto-enrollment. |
| 1.9.0 | To be scheduled | CMP certificate enrollment. |
| 1.10.0 | To be scheduled | Workload identity integrations, including SPIFFE/SPIRE and Kubernetes. |
| 1.11.0 | To be scheduled | SSH user and host certificate authority. |
| 1.12.0 | To be scheduled | Timestamping authority and code-signing service. |

## Major releases and upgrades

We plan to review the need for a 2.0.0 release six to nine months after 1.0.0. A major release is appropriate when a necessary compatibility change cannot reasonably be made within the existing major version. No 2.0.0 scope or date is committed.

Customers may skip minor releases. Before a major release, we intend to test a direct upgrade from 1.0.0 with representative data and both deployment layouts, and publish the migration steps, backup and restore instructions, and rollback limits. See [Upgrading](Upgrading) for the currently supported upgrade procedure.
