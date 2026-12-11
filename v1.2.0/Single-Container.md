> Documentation for Qertum **1.2.0**. [Latest documentation](/Qertum/qertum/wiki/Home) · [All versions](/Qertum/qertum/wiki/Versions)

# Single Container

All services except EST run in one container, supervised inside it, sharing one `/data` volume. Valkey runs inside the container, bound to loopback with nothing on disk. This is the quickest way to a working CA.

Not included: **EST**. If you need EST, use [Multi Container](/Qertum/qertum/wiki/v1.2.0/Multi-Container).

## Run it

```bash
docker run -d --name qertum \
  -e QERTUM_HOST=localhost \
  -e IdentityService__SeedAdminPassword='choose-a-strong-password' \
  -p 127.0.0.1:8080:8080 -p 127.0.0.1:8081:8081 -p 127.0.0.1:8082:8082 -p 8083:8083 \
  -v qertum-data:/data \
  --restart unless-stopped \
  qertum/qertum:1.2.0
```

- `QERTUM_HOST` is the public address: the exact name or IP that browsers and ACME clients type to reach Qertum. **Set it.** The default, `localhost`, only works from the machine itself. Use the public-facing name itself, not an internal name that NAT, a DNS alias or a proxy translates to it: Qertum puts this text into the sign-in redirect and the issuer URL, and the browser's address must match it exactly. Browse to Qertum with exactly the text you gave as `QERTUM_HOST`: `localhost`, `127.0.0.1` and the machine's LAN IP are different values, and a browser address that differs from it fails sign-in with `The specified 'redirect_uri' is not valid for this client application` (ID2043).
- Published host ports must **equal** the container ports. Qertum advertises these port numbers in the OIDC authority and the ACME directory URL. If you must remap one, set the matching `WEB_PORT`, `IDENTITY_PORT`, `API_PORT` or `ACME_PORT` to the same value, and use a host name or IP address as `QERTUM_HOST`, not `localhost` (see [Troubleshooting](/Qertum/qertum/wiki/v1.2.0/Troubleshooting#i-remapped-a-port-and-sign-in-or-acme-broke)).
- `/data` can be a named volume (as above) or a bind mount such as `/srv/qertum:/data`. The container starts as root only to make `/data` writable for its unprivileged user (UID 1654), then drops privileges.

Check it started:

```bash
docker ps --filter name=qertum         # STATUS should become "healthy"
docker logs qertum | tail -30           # lists the web, identity, API and ACME addresses
```

For a remote Docker host, use an SSH tunnel with matching ports:

```bash
ssh -N -L 8080:127.0.0.1:8080 -L 8081:127.0.0.1:8081 -L 8082:127.0.0.1:8082 user@docker-host
```

Keep `QERTUM_HOST=localhost` and open `http://localhost:8080` locally. For normal remote access, follow [TLS and Reverse Proxy](/Qertum/qertum/wiki/v1.2.0/TLS-and-Reverse-Proxy). The supplied Unraid compose file uses web port 8090; forward 8090 instead of 8080 when using it.

## First login and onboarding

1. Browse to `http://localhost:8080` on the Docker host. Browser/API HTTP ports bind to loopback. For remote access, use the TLS proxy setup below.
2. Sign in as `admin` with the password you set in `IdentityService__SeedAdminPassword`. If you left it unset, the password is `password`, and the first login forces you to change it before anything else works.
3. Follow the onboarding flow to **create or import your root CA**. You can generate a root in the browser, import an existing one (PEM, PKCS#7 or PKCS#12), or use an offline root with an online intermediate.
4. Download the root certificate and install it as a trust anchor on every client that will rely on it. See [TLS and Reverse Proxy](/Qertum/qertum/wiki/v1.2.0/TLS-and-Reverse-Proxy#trusting-the-root).

The seed password is read only while the identity store is empty. Changing the variable later does not change an existing password.

## Two protocol defaults that start closed

- **ACME `http-01` validates nothing** until you add at least one network (CIDR) that the CA may connect to under *Settings*. The list starts empty. `dns-01` does not use it.
- **ACME and EST requests start `Pending`** and wait for an approver unless you turn on auto-approval in *Settings*.

## Point an ACME client at it

The directory URL is `http://<QERTUM_HOST>:8083/acme/directory`. The enrollment wizard in the web UI shows ready-to-paste examples for certbot, acme.sh and cert-manager. The client must already trust your root, or its TLS handshake fails; do not use `--insecure`.

## Compose file

The same run as a Compose file:

```yaml
services:
  qertum:
    image: qertum/qertum:1.2.0
    container_name: qertum
    restart: unless-stopped
    environment:
      QERTUM_HOST: "localhost"
      IdentityService__SeedAdminPassword: "choose-a-strong-password"
    ports:
      - "127.0.0.1:8080:8080"
      - "127.0.0.1:8081:8081"
      - "127.0.0.1:8082:8082"
      - "8083:8083"
    volumes:
      - qertum-data:/data
volumes:
  qertum-data:
```

## Stop, start, update

```bash
docker stop qertum          # graceful: waits for the services to exit
docker start qertum
docker logs -f qertum
```

To install a newer release, see [Upgrading](/Qertum/qertum/wiki/v1.2.0/Upgrading). **Take a backup first.**

## Metrics

To send metrics to Prometheus 3.x, set `OTEL_EXPORTER_OTLP_METRICS_ENDPOINT` in the `.env` file; the compose file passes it to the container. Each process inside reports its own name. Prometheus needs its OTLP receiver turned on: see [Prometheus Metrics](/Qertum/qertum/wiki/v1.2.0/Prometheus-Metrics).

## Limits to know

- One container means one failure domain and no independent scaling. Fine for a lab or a small CA.
- Plain HTTP puts tokens and credentials on the wire. Bind it to loopback for a local trial; put TLS in front of web, identity and API for remote use. ACME is never put behind a TLS-terminating proxy. See [TLS and Reverse Proxy](/Qertum/qertum/wiki/v1.2.0/TLS-and-Reverse-Proxy).
