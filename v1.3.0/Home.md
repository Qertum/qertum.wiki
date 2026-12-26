> Documentation for Qertum **1.3.0**. [Latest documentation](/Qertum/qertum/wiki/Home) · [All versions](/Qertum/qertum/wiki/Versions)

# Qertum documentation

Qertum is a self-hosted certificate authority with post-quantum support. It issues, tracks, renews and revokes X.509 certificates through a web UI, a REST API, the `qca` command line, and standard ACME and EST clients. Storage is SQLite; there is no external database, message broker or cloud dependency.

This wiki covers running Qertum on your own server or development machine.

## Start here

| I want to... | Read |
|---|---|
| Understand the moving parts | [Architecture](/Qertum/qertum/wiki/v1.3.0/Architecture) |
| Check what I need before installing | [Requirements and Getting the Image](/Qertum/qertum/wiki/v1.3.0/Requirements-and-Getting-the-Image) |
| Run it on one server with the least effort | [Single Container](/Qertum/qertum/wiki/v1.3.0/Single-Container) |
| Run it with EST, or expose only ACME and EST | [Multi Container](/Qertum/qertum/wiki/v1.3.0/Multi-Container) |
| Run it from source to try it or develop on it | [Local Development](/Qertum/qertum/wiki/v1.3.0/Local-Development) |
| Request and manage certificates in the browser, page by page | [Using the Web UI](/Qertum/qertum/wiki/v1.3.0/Using-the-Web-UI) |
| Script it from a terminal | [Using the CLI](/Qertum/qertum/wiki/v1.3.0/Using-the-CLI) |
| Integrate with the REST API | [Using the REST API](/Qertum/qertum/wiki/v1.3.0/Using-the-REST-API) |
| Look up an environment variable or port | [Configuration Reference](/Qertum/qertum/wiki/v1.3.0/Configuration-Reference) |
| Send metrics to Prometheus | [Prometheus Metrics](/Qertum/qertum/wiki/v1.3.0/Prometheus-Metrics) |
| Put TLS in front of it | [TLS and Reverse Proxy](/Qertum/qertum/wiki/v1.3.0/TLS-and-Reverse-Proxy) |
| Check algorithms, standards and libraries | [Cryptography](/Qertum/qertum/wiki/v1.3.0/Cryptography) |
| Assess quantum exposure | [Post-quantum readiness](/Qertum/qertum/wiki/v1.3.0/Post-Quantum-Readiness) |
| Back up, restore, or move to new hardware | [Backup and Restore](/Qertum/qertum/wiki/v1.3.0/Backup-and-Restore) |
| Use an external identity provider, or require step-up authentication | [Identity Providers](/Qertum/qertum/wiki/v1.3.0/Identity-Providers) |
| Recover from a compromised CA key | [Issuer Compromise Recovery](/Qertum/qertum/wiki/v1.3.0/Issuer-Compromise-Recovery) |
| Install a new release | [Upgrading](/Qertum/qertum/wiki/v1.3.0/Upgrading) |
| See planned releases | [Roadmap](/Qertum/qertum/wiki/v1.3.0/Roadmap) |
| Check that an image or download is a genuine signed release | [Verify a Release](/Qertum/qertum/wiki/v1.3.0/Verify-a-Release) |
| Meet GDPR, NIS2 or eIDAS duties, or see what personal data Qertum keeps | [Compliance](/Qertum/qertum/wiki/v1.3.0/Compliance) |
| Fix something that does not work | [Troubleshooting](/Qertum/qertum/wiki/v1.3.0/Troubleshooting) |

## Before you start

- **Back up `/data`.** It holds your CA private key. Losing it loses the CA. See [Backup and Restore](/Qertum/qertum/wiki/v1.3.0/Backup-and-Restore).
- **Pick the deployment that matches your needs.** The single container has no EST endpoint, by design. If you need EST, use the multi-container layout.
- **Clients must trust your root.** Nothing validates a Qertum certificate until its root is installed as a trust anchor on the relying party. See [TLS and Reverse Proxy](/Qertum/qertum/wiki/v1.3.0/TLS-and-Reverse-Proxy#trusting-the-root).
- **Documentation follows releases.** These pages describe one release of Qertum. If you run an older release, open the matching version from [Versions](Versions).
