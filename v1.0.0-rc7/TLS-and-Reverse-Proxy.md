> Documentation for Qertum **1.0.0-rc7**. [Latest documentation](/Qertum/qertum/wiki/Home) · [All versions](/Qertum/qertum/wiki/Versions)

# TLS and Reverse Proxy

Browser/API backend listeners use HTTP and bind to host loopback in the supplied compose files. Keep them private: remote users must reach a TLS proxy, because HTTP exposes passwords and bearer tokens. Multi-container HTTP also requires an explicit insecure-lab opt-in. ACME and EST use their own protocol listeners.

## What can sit behind a TLS proxy

| Service | Behind a TLS-terminating proxy? |
|---|---|
| Web UI (8080), Identity (8081), API (8082) | **Yes** |
| ACME (8083) | **No.** Leave it out of the proxy. ACME clients sign the request URL into each request, and behind a proxy the service answers "URL mismatch". ACME runs plain HTTP, or terminates TLS itself (multi container) |
| EST (8084, multi container) | Only a proxy that passes TCP through or forwards the client certificate. The EST container terminates TLS itself by default |

## Per-port, not per-subdomain

Qertum builds every advertised URL from one host name plus each service's port. A proxy therefore keeps the same shape: `https://ca.example.com:8080`, `:8081`, `:8082`, each forwarded to the container's port of the same number. Merging everything onto port 443 or onto subdomains is not supported.

## Steps (single container)

1. Run a TLS proxy (Caddy, Traefik, nginx) listening on 8080, 8081 and 8082 and forwarding to the container. A Caddy example:

   ```
   ca.example.com:8080 { reverse_proxy qertum:8080 }
   ca.example.com:8081 { reverse_proxy qertum:8081 }
   ca.example.com:8082 { reverse_proxy qertum:8082 }
   ```

   Run it as a second service on the same Docker network as `qertum`, and do **not** publish the container's own 8080–8082 to the host any more (the proxy owns those ports). Caddy's automatic HTTPS also needs port 80 reachable for its certificate challenge, or you supply your own certificates.
   **Supplied Unraid compose file:** it advertises `WEB_PORT=8090`. Keep that value and change the
   first Caddy rule to `ca.example.com:8090 { reverse_proxy qertum:8080 }`; the proxy publishes
   `8090:8090`, `8081:8081` and `8082:8082`. Browse to `https://ca.example.com:8090`.
   Remove all three original browser/API mappings from `qertum` (`8090:8080`, `8081:8081`,
   `8082:8082`, including their loopback prefixes). Keep only ACME's `8083:8083` mapping there.
   In a compose override, use `ports: !override ["8083:8083"]`; ordinary list merging would retain
   the backend mappings. Alternatively override the container's `environment.WEB_PORT` to `"8080"`
   and use public port 8080 consistently. A mismatched advertised web port breaks the sign-in redirect.
2. Set `QERTUM_HOST` to the proxy's public host name, exactly as users type it in the browser. Not an internal name or IP that the proxy, NAT or a DNS alias maps it to: sign-in accepts only the address built from `QERTUM_HOST`.
3. Set `QERTUM_PUBLIC_SCHEME=https`. The web, identity and API addresses Qertum advertises, and the web sign-in redirect it registers, then use `https://`, and the HTTP-transport flags default to their secure values (`IdentityService__DisableTransportSecurity=false`, `OpenIdConnect__RequireHttpsMetadata=true`, `Identity__RequireHttpsMetadata=true`). Any of them can still be set explicitly. The default is `http`, which changes nothing but logs a warning at every start, and the API and web UI log one again on startup, because sign-in, tokens and the admin password then travel unencrypted. ACME is not covered: its addresses stay `http://` because ACME must not sit behind a TLS-terminating proxy.
4. Set `QERTUM_TRUSTED_PROXIES` to the proxy's IP address or network, comma-separated for several (for example the Docker network both containers share: `docker network inspect <network>` shows its subnet, such as `172.18.0.0/16`). It is required with `QERTUM_PUBLIC_SCHEME=https`; without it the container stops at start (exit 64).
5. Re-create the container.

With `QERTUM_PUBLIC_SCHEME=https` the web, identity and API services take the client's scheme and address from the proxy's `X-Forwarded-Proto` and `X-Forwarded-For` headers, and only from the addresses in `QERTUM_TRUSTED_PROXIES`: a request from anywhere else keeps its own scheme and address, whatever headers it sends. Still keep 8080–8082 unpublished, so the proxy stays the only way in. The proxy must send `X-Forwarded-Proto: https` and preserve the original `Host` header (Caddy and Traefik do both by default; nginx needs `proxy_set_header Host $host`). The identity service builds its endpoint URLs from the incoming request's scheme and host.

Every Qertum service already sends `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer`, `X-Frame-Options: DENY` and a `Content-Security-Policy` (the web UI and the sign-in pages a full one that allows scripts from Qertum itself only; the API, ACME and EST `frame-ancestors 'none'`). Do not add these in the proxy as well: a second copy of a header can leave the browser to pick between them, and a second Content-Security-Policy is enforced on top of the first. The web UI loads no fonts, icons or scripts from other sites, so it also works without internet access. Adding `Strict-Transport-Security` at the proxy is fine and recommended, because only the proxy knows the connection is https.

## Multi container

Set `QERTUM_SCHEME=https` and `QERTUM_TRUSTED_PROXIES` in `.env`. Run the proxy on the compose
`qertum` network and remove backend `ports:` entries for web, identity and API (a compose override
can set `ports: !reset []` for each). Only the proxy publishes 8080–8082.

For example, save this as `deploy/multi-container/docker-compose.proxy.yml`, adjusting the hostname
and choosing a subnet that does not overlap existing networks:

```yaml
services:
  webfrontend:
    ports: !reset []
  identityservice:
    ports: !reset []
  apiservice:
    ports: !reset []
  proxy:
    image: caddy:2
    restart: unless-stopped
    ports:
      - "80:80"
      - "8080:8080"
      - "8081:8081"
      - "8082:8082"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - proxy-data:/data
      - proxy-config:/config
    networks:
      qertum:
        aliases: [ca.example.com]
networks:
  qertum:
    ipam:
      config:
        - subnet: 172.30.0.0/24
volumes:
  proxy-data:
  proxy-config:
```

Set `QERTUM_HOST=ca.example.com`, `QERTUM_SCHEME=https` and
`QERTUM_TRUSTED_PROXIES=172.30.0.0/24` in `.env` for this example. Public DNS must point the name
to the Docker host. Save the following beside the override as `Caddyfile`:

```caddyfile
https://ca.example.com:8080 { reverse_proxy webfrontend:8080 }
https://ca.example.com:8081 { reverse_proxy identityservice:8081 }
https://ca.example.com:8082 { reverse_proxy apiservice:8082 }
```

Start with `docker compose -f deploy/multi-container/docker-compose.yml -f deploy/multi-container/docker-compose.proxy.yml --env-file deploy/multi-container/.env up -d`.
Add the bind override too when using existing bind-mounted data. The proxy's network alias supplies
the internal resolution; public clients use DNS. Wait for its TLS certificates before diagnosing
service health, because API/web need identity metadata through that HTTPS listener.

That name must resolve to the proxy **inside the containers too**:
add `ca.example.com` as a network alias of the proxy on `qertum`, or configure DNS to an address
reachable by both clients and containers. Web and API fetch identity metadata from
`https://ca.example.com:8081`, so host loopback is not a working backchannel. Supply a certificate
trusted by browsers and the Qertum containers; for a private TLS CA, install its root in those
containers' trust store. ACME certificate challenges may need port 80, or provide proxy certificates.

Find the actual proxy network/address with `docker network inspect` and set
`QERTUM_TRUSTED_PROXIES` accordingly. Identity refuses direct HTTP in this mode. Do not proxy ACME
or EST through these listeners. See [Multi Container](/Qertum/qertum/wiki/v1.0.0-rc7/Multi-Container#browserapi-access) for the
explicit HTTP lab opt-in and [Single Container](/Qertum/qertum/wiki/v1.0.0-rc7/Single-Container) for a local SSH-tunnel trial.

## Trusting the root

Clients reject certificates from Qertum until its root is installed as a trust anchor. Download the root from the onboarding page, the enrollment wizard, or `GET /v1/ca/certificate` (`?format=pem`, `der` or `p7b`), and install it on every relying party **before** pointing an ACME or EST client at the CA. Each client's TLS handshake fails until it is. Do not work around this with `--insecure`.

On ECDSA roots created by early versions, OpenSSL 3 may refuse the chain with "Certificate public key has explicit ECC parameters". Settings, Authority and `qca ca info` warn when the root is affected; the fix is to replace the CA and reissue.
