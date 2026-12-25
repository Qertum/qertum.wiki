> Development documentation, ahead of the releases. Newest release: **1.2.0**. See [Versions](Versions) for the documentation of a release.

# Qertum documentation

Qertum is a self-hosted certificate authority with post-quantum support. It issues, tracks, renews and revokes X.509 certificates through a web UI, a REST API, the `qca` command line, and standard ACME and EST clients. Storage is SQLite; there is no external database, message broker or cloud dependency.

This wiki covers running Qertum on your own server or development machine.

## Start here

| I want to... | Read |
|---|---|
| Understand the moving parts | [Architecture](Architecture) |
| Check what I need before installing | [Requirements and Getting the Image](Requirements-and-Getting-the-Image) |
| Run it on one server with the least effort | [Single Container](Single-Container) |
| Run it with EST, or expose only ACME and EST | [Multi Container](Multi-Container) |
| Run it from source to try it or develop on it | [Local Development](Local-Development) |
| Request and manage certificates in the browser, page by page | [Using the Web UI](Using-the-Web-UI) |
| Script it from a terminal | [Using the CLI](Using-the-CLI) |
| Integrate with the REST API | [Using the REST API](Using-the-REST-API) |
| Look up an environment variable or port | [Configuration Reference](Configuration-Reference) |
| Send metrics to Prometheus | [Prometheus Metrics](Prometheus-Metrics) |
| Put TLS in front of it | [TLS and Reverse Proxy](TLS-and-Reverse-Proxy) |
| Check algorithms, standards and libraries | [Cryptography](Cryptography) |
| Assess quantum exposure | [Post-quantum readiness](Post-Quantum-Readiness) |
| Back up, restore, or move to new hardware | [Backup and Restore](Backup-and-Restore) |
| Use an external identity provider, or require step-up authentication | [Identity Providers](Identity-Providers) |
| Recover from a compromised CA key | [Issuer Compromise Recovery](Issuer-Compromise-Recovery) |
| Install a new release | [Upgrading](Upgrading) |
| See planned releases | [Roadmap](Roadmap) |
| Check that an image or download is a genuine signed release | [Verify a Release](Verify-a-Release) |
| Meet GDPR, NIS2 or eIDAS duties, or see what personal data Qertum keeps | [Compliance](Compliance) |
| Fix something that does not work | [Troubleshooting](Troubleshooting) |

## Before you start

- **Back up `/data`.** It holds your CA private key. Losing it loses the CA. See [Backup and Restore](Backup-and-Restore).
- **Pick the deployment that matches your needs.** The single container has no EST endpoint, by design. If you need EST, use the multi-container layout.
- **Clients must trust your root.** Nothing validates a Qertum certificate until its root is installed as a trust anchor on the relying party. See [TLS and Reverse Proxy](TLS-and-Reverse-Proxy#trusting-the-root).
- **Documentation follows releases.** These pages describe one release of Qertum. If you run an older release, open the matching version from [Versions](Versions).
