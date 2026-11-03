> Documentation for the image tag **1.0.0-rc4.3**. See [Versions](Versions) for the documentation of a release.

# TLS and Reverse Proxy

By default every service speaks plain HTTP, including the OIDC authority. That is fine on a trusted LAN. It is not fine on an untrusted network: bearer tokens and ACME account keys would cross it in the clear.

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
2. Set `QERTUM_HOST` to the proxy's public host name, exactly as users type it in the browser. Not an internal name or IP that the proxy, NAT or a DNS alias maps it to: sign-in accepts only the address built from `QERTUM_HOST`.
3. Set `QERTUM_PUBLIC_SCHEME=https`. The web, identity and API addresses Qertum advertises, and the web sign-in redirect it registers, then use `https://`, and the HTTP-transport flags default to their secure values (`IdentityService__DisableTransportSecurity=false`, `OpenIdConnect__RequireHttpsMetadata=true`, `Identity__RequireHttpsMetadata=true`). Any of them can still be set explicitly. The default is `http`, which changes nothing but logs a warning at every start, and the API and web UI log one again on startup, because sign-in, tokens and the admin password then travel unencrypted. ACME is not covered: its addresses stay `http://` because ACME must not sit behind a TLS-terminating proxy.
4. Set `QERTUM_TRUSTED_PROXIES` to the proxy's IP address or network, comma-separated for several (for example the Docker network both containers share: `docker network inspect <network>` shows its subnet, such as `172.18.0.0/16`). It is required with `QERTUM_PUBLIC_SCHEME=https`; without it the container stops at start (exit 64).
5. Re-create the container.

With `QERTUM_PUBLIC_SCHEME=https` the web, identity and API services take the client's scheme and address from the proxy's `X-Forwarded-Proto` and `X-Forwarded-For` headers, and only from the addresses in `QERTUM_TRUSTED_PROXIES`: a request from anywhere else keeps its own scheme and address, whatever headers it sends. Still keep 8080–8082 unpublished, so the proxy stays the only way in. The proxy must send `X-Forwarded-Proto: https` and preserve the original `Host` header (Caddy and Traefik do both by default; nginx needs `proxy_set_header Host $host`). The identity service builds its endpoint URLs from the incoming request's scheme and host.

Every Qertum service already sends `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer`, `X-Frame-Options: DENY` and a `Content-Security-Policy` (the web UI and the sign-in pages a full one that allows scripts from Qertum itself only; the API, ACME and EST `frame-ancestors 'none'`). Do not add these in the proxy as well: a second copy of a header can leave the browser to pick between them, and a second Content-Security-Policy is enforced on top of the first. The web UI loads no fonts, icons or scripts from other sites, so it also works without internet access. Adding `Strict-Transport-Security` at the proxy is fine and recommended, because only the proxy knows the connection is https.

## Multi container

Set `QERTUM_SCHEME=https` and `QERTUM_TRUSTED_PROXIES` in `.env` for web, identity and API behind a proxy; as above, they then trust `X-Forwarded-*` headers from the proxy's addresses only, and their ports should be published to the proxy only. The identity service then also refuses plain HTTP that reaches its port directly (`IdentityService__DisableTransportSecurity` defaults to `false`, as in the single container). Never set it for ACME or EST, which never trust those headers. See [Multi Container](Multi-Container#acme-no-tls-terminating-proxy) for ACME TLS.

## Trusting the root

Clients reject certificates from Qertum until its root is installed as a trust anchor. Download the root from the onboarding page, the enrollment wizard, or `GET /v1/ca/certificate` (`?format=pem`, `der` or `p7b`), and install it on every relying party **before** pointing an ACME or EST client at the CA. Each client's TLS handshake fails until it is. Do not work around this with `--insecure`.

On ECDSA roots created by early versions, OpenSSL 3 may refuse the chain with "Certificate public key has explicit ECC parameters". Settings, Authority and `qca ca info` warn when the root is affected; the fix is to replace the CA and reissue.
