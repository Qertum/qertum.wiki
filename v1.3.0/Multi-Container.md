> Documentation for Qertum **1.3.0**. [Latest documentation](/Qertum/qertum/wiki/Home) · [All versions](/Qertum/qertum/wiki/Versions)

# Multi Container

One container per service (identity, API, web, ACME, EST, queue consumer) plus Valkey, all from the same image on one host with one shared volume. Choose it when you need **EST**, or want ACME and EST reachable on a wider network without exposing the API, identity or web UI.

It is not scale-out. Run exactly one of each service.

## Quick start

1. Get the image: [Requirements and Getting the Image](/Qertum/qertum/wiki/v1.3.0/Requirements-and-Getting-the-Image). You need the `deploy/multi-container/` folder from the same release (it holds `docker-compose.yml` and `.env.example`).
2. Create your settings file:

   ```bash
   cp deploy/multi-container/.env.example deploy/multi-container/.env
   ```

   Edit `.env` (values below).
3. Provide an EST server certificate and key (see [EST](#est-tls-terminated-by-the-service)).
4. Start:

   ```bash
   docker compose -f deploy/multi-container/docker-compose.yml \
     --env-file deploy/multi-container/.env up -d
   ```

Services start in dependency order on health: Valkey and identity, then the API, then web, ACME, EST and the queue consumer. Configure the TLS proxy below, browse to `https://<QERTUM_HOST>:8080` and sign in as `admin`, as described under [Single Container](/Qertum/qertum/wiki/v1.3.0/Single-Container#first-login-and-onboarding).

## Settings (`.env`)

| Variable | Required | Meaning |
|---|---|---|
| `QERTUM_IMAGE` | yes | Image reference |
| `QERTUM_HOST` | yes | Public name or IP that browsers, ACME/EST clients **and the other containers** use, exactly as users type it (no NAT, DNS alias or other name in between; a different browser address fails sign-in with ID2043). **Not `localhost`**: inside a container that is the container itself, and `apiservice` and `webfrontend` refuse to start (exit 64). On Docker Desktop, `host.docker.internal` works for a local trial |
| `QERTUM_EST_TLS_CERT`, `QERTUM_EST_TLS_KEY` | yes | Host paths of the EST server certificate chain and key (PEM) |
| `QERTUM_DATA` | no | Existing absolute host path with `docker-compose.bind.yml`; otherwise keep the default named volume `qertum-data`. See below. |
| `QERTUM_SCHEME` | no | `http` (default) or `https` for web, identity and API when a proxy terminates TLS for them. Never for ACME or EST  With `http` the web, identity and API containers log a warning at every start, and the API and web UI log one again on startup: sign-in, tokens and the admin password are then unencrypted. |
| `QERTUM_TRUSTED_PROXIES` | with `QERTUM_SCHEME=https` | The TLS proxy's IP addresses or CIDR networks, comma-separated (for example the compose network's subnet). Web, identity and API take `X-Forwarded-Proto`/`X-Forwarded-For` from these addresses only; with `QERTUM_SCHEME=https` and no value those three containers exit 64 |
| `WEB_PORT`, `IDENTITY_PORT`, `API_PORT`, `ACME_PORT`, `EST_PORT` | no | Advertised and published ports (defaults 8080–8084). Containers always listen on 8080–8084 inside |
| `ACME_SCHEME` | no | `http` (default) or `https`; the scheme ACME advertises. Use `https` only when the ACME container terminates TLS itself |
| `QERTUM_BIND_ADDRESS` | no | Browser/API host binding; default `127.0.0.1`. Use a TLS proxy for remote access. |
| `QERTUM_ALLOW_INSECURE_HTTP` | no | Default `false`; explicit `true` permits a deliberately isolated plaintext lab. Requires a reachable bind address and public authority. |
| `SEED_ADMIN_PASSWORD` | no | First-run admin password. Unset means `password`, which the first login forces you to change |
| `VALKEY_ADDRESS` | no | Container environment, not set by the compose file: `host:port` of an external Valkey to use instead of the `cache` service (default `cache:6379`). The older name `REDIS_ADDRESS` is still read |

## Metrics

To send metrics to Prometheus 3.x, set `OTEL_EXPORTER_OTLP_METRICS_ENDPOINT` in `.env`; the compose file passes it to every container. Each container reports its own name; leave `OTEL_SERVICE_NAME` unset. Prometheus needs its OTLP receiver turned on and must be on the `qertum` network: see [Prometheus Metrics](/Qertum/qertum/wiki/v1.3.0/Prometheus-Metrics).

## Layout

- Containers are named `qertum-<service>` (`qertum-apiservice`, `qertum-cache`, ...). The backup scripts depend on these names; do not rename them.
- CA hosts (API, ACME, EST, queue consumer) mount the full `/data` volume. Identity mounts only
  `/data/identity`; web mounts only `/data/web` into its own Data Protection key directory. Neither
  identity nor web can read the CA database, issuer keys or CA Data Protection keys through these mounts.
- The initializer creates the two subdirectories and fixes their ownership before identity/web start.
  It preserves every existing file and copies the legacy identity seed secret into `identity/` only
  when needed. Web sessions from earlier deployments need a fresh sign-in once; new web keys persist.
- API, ACME, EST and the queue consumer mount the volume but see `/data/identity` and `/data/web` as
  empty in-memory directories, so a compromised CA host cannot read the identity provider's users,
  signing keys and secret storage or the web key ring (from 1.0.0). API and the queue consumer get
  `identity/audit-logs` back read-only for audit checkpoints. The CA hosts still share the SQLite
  database and CA keys, as this deployment requires.
- The disk layout remains compatible with single-container backups. The `qertum-data-init` container
  is the only one that mounts the whole volume; the backup and restore wrappers take it from there, so
  archives include identity and web state.
- Valkey remains internal and never published.

## Existing bind-mounted data

The default compose file requires Docker Engine 26+ and Compose 2.35+ for named-volume subdirectory
mounts. Its default named volume remains unchanged. Do not rename it or change the compose project
when upgrading. A `QERTUM_DATA` host path requires the bind override; without it compose refuses the
invalid named-volume source instead of starting with an empty identity store.

For an existing host directory, keep that exact absolute path and add the override:

```sh
QERTUM_DATA=/srv/qertum docker compose \
  -f deploy/multi-container/docker-compose.yml \
  -f deploy/multi-container/docker-compose.bind.yml \
  --env-file deploy/multi-container/.env up -d
```

The override requires Compose 2.24.4+ (`!override`). It binds the original root to CA hosts and only
its `identity/` and `web/` directories to the other two services. Nothing moves or gets deleted.
Back up before recreating containers. Restores still use the existing wrappers and `/data` layout.

## Browser/API access

Browser, identity and API ports now bind to `127.0.0.1` by default. Remote users must use a TLS proxy.
Configure `QERTUM_SCHEME=https`, set `QERTUM_TRUSTED_PROXIES` to the proxy's actual IP/subnet, and
follow [TLS and Reverse Proxy](https://github.com/Qertum/qertum/wiki/TLS-and-Reverse-Proxy).
The proxy must share the compose network; containers must resolve `QERTUM_HOST` to that proxy,
so web/API can fetch the advertised identity authority. Host loopback cannot serve that backchannel.
Unpublish the three backend ports when the proxy owns the public ports.

Plain HTTP without `QERTUM_ALLOW_INSECURE_HTTP=true` stops web, identity and API with an actionable
error. For a deliberately isolated HTTP lab, set that opt-in and `QERTUM_BIND_ADDRESS` to an interface
reachable from clients **and containers** (for example `0.0.0.0`); set `QERTUM_HOST` accordingly.
Passwords and bearer tokens then cross that network unencrypted. Binding opt-in alone does not
silently enable HTTP. ACME/EST retain their separate protocol listeners.

## EST: TLS terminated by the service

EST re-enrollment (`/simplereenroll`) uses the client certificate as the credential, so the EST container terminates TLS itself. Mount a PEM certificate chain and key through `QERTUM_EST_TLS_CERT` and `QERTUM_EST_TLS_KEY`.

- The key must be readable by UID 1654, for example `chown 1654 tls.key && chmod 400 tls.key`.
- The service **refuses to start** without both files. It never falls back to plain HTTP.
- Clients must trust the issuer of that server certificate. Qertum does not issue it for you (a bootstrap circle); use your existing PKI, or a self-signed certificate for a lab.

By default `Est:RequireHttps` is on, so `/simpleenroll` over plain HTTP answers 401.

## ACME: no TLS-terminating proxy

ACME clients sign the request URL into every request, and the service compares it with the scheme and host it sees. Behind a TLS-terminating proxy it answers "URL mismatch". This is a requirement, not a setting to work around. By default ACME speaks plain HTTP on `ACME_PORT`.

To have ACME serve TLS itself, add a Compose override for `acmeservice` that sets `ASPNETCORE_URLS=https://0.0.0.0:8083`, `Kestrel__Certificates__Default__Path` and `Kestrel__Certificates__Default__KeyPath`, and mounts the PEM files. Then set `ACME_SCHEME=https` in `.env` so the directory and order links advertise `https`.

## TPM-sealed keys (optional)

To seal the key ring to a TPM 2.0 chip, pass the device and its group to every container with the opt-in override:

```bash
TPM_DEVICE=/dev/tpmrm0 TPM_GROUP=105 docker compose \
  -f deploy/multi-container/docker-compose.yml \
  -f deploy/multi-container/docker-compose.tpm.yml \
  --env-file deploy/multi-container/.env up -d
```

Qertum unseals a wrapping key into process memory; encryption and CA signing still run in software.
The sealed blob needs its original TPM, so a backup restored onto other hardware cannot decrypt
the CA key. Read [Backup and Restore](/Qertum/qertum/wiki/v1.3.0/Backup-and-Restore#tpm-sealed-keys-and-moving-hardware) before enabling it.
The 2026-11-09 check on one x86_64 firmware TPM 2.0 (Microsoft Pluton, AMD Ryzen AI Max+ 395) covered all six non-root service processes, CA and identity-provider
migration to TPM storage, two whole-stack restarts, issuing and reading existing keys, migration back to file keys,
and a healthy whole-stack restart without a device. Separate disposable software-TPM tests verified failure
after clearing or replacing its state. Physical clear or replacement, discrete TPM chips, other firmware TPMs and arm64 remain untested.
Try it on a spare installation first.

## Moving from the single container

1. Take a backup with the single-container `backup.sh` ([Backup and Restore](/Qertum/qertum/wiki/v1.3.0/Backup-and-Restore)), then stop that container.
2. Keep the same volume, or use the bind override above with the same absolute `QERTUM_DATA` path. Identity is already under `/data/identity`; no state moves. Configure the TLS proxy before starting.
3. Keep `QERTUM_HOST` and the ports the same so the issuer and redirect URIs do not change.
