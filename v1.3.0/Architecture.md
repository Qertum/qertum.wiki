> Documentation for Qertum **1.3.0**. [Latest documentation](/Qertum/qertum/wiki/Home) · [All versions](/Qertum/qertum/wiki/Versions)

# Architecture

![Qertum 1.3.0 architecture: services, integrations and manual CA trust hierarchy](https://raw.githubusercontent.com/wiki/Qertum/qertum/v1.3.0/images/architecture.svg)

This is the complete architecture for **1.3.0**. Each release has its own version-labelled diagram,
preserved with its documentation. Key protection and integrations shown are available in that release.
The tree illustrates manual CA ceremonies between independent installations, each with its own database and keys.

## Cryptography

Qertum designs no cryptographic algorithms of its own. It combines primitives from
[BouncyCastle](https://www.bouncycastle.org/) and [.NET cryptography](https://learn.microsoft.com/en-us/dotnet/standard/security/cryptography-model)
according to published standards and IETF drafts. On Linux, .NET uses [OpenSSL](https://openssl-library.org/).
See [algorithms, standards and libraries](/Qertum/qertum/wiki/v1.3.0/Cryptography) for details.

## Services

Qertum is a set of small services that share one data directory.

| Service | Role | Listens on |
|---|---|---|
| `webfrontend` | Blazor web UI; signs users in through OpenID Connect | 8080 |
| `identityservice` | Built-in OpenID Connect provider (users, clients, roles). Replaceable by any OIDC provider | 8081 |
| `apiservice` | REST API under `/v1`; also serves the CRL (`/crl`) and OCSP responder (`/ocsp`). The only service that creates or migrates the database schema | 8082 |
| `acmeservice` | ACME server (RFC 8555) at `/acme/*` | 8083 |
| `estservice` | EST server (RFC 7030) at `/.well-known/est/*`. Multi-container only. Always serves HTTPS | 8084 |
| `queueconsumer` | Background worker: signs approved requests, finalizes revocations, auto-renews, delivers webhooks, refreshes the CRL. No port | none |
| Valkey (Redis-compatible, BSD-3-Clause) | Shared cache for the published CRL and ACME nonces. Safe to lose; rebuilt on demand | 6379, internal |

The `qca` command-line client talks to the API over REST, like the web UI does.

## Why Valkey, not Redis

The shared cache was Redis until 1.0.0-rc5 and is now [Valkey](https://valkey.io/), for licensing reasons:

- Since Redis 7.4 the server is no longer BSD-licensed; Redis 8 is offered only under RSALv2, SSPLv1 or
  AGPLv3. None of them fits a server that Qertum ships inside its own MIT-licensed images.
- Valkey is the Linux Foundation fork of Redis 7.2 and stays under the BSD-3-Clause licence. Its licence
  is included with the images (`licenses/valkey/`, `THIRD-PARTY-NOTICES.txt`).
- Valkey speaks the same protocol. Qertum still uses the MIT-licensed StackExchange.Redis client and the
  `Aspire.StackExchange.Redis.DistributedCaching` package: those are client libraries for the protocol,
  not the Redis server, so their names stay. The plan is to move to Valkey's own .NET client (Valkey GLIDE)
  once Aspire supports it.
- Because only common commands are used, the cache also works against a Redis-compatible server you run
  yourself (point `ConnectionStrings__cache`, or `VALKEY_ADDRESS` in the multi-container layout, at it).
  Only Valkey is tested and shipped.
- Nothing else changed: the cache holds only the published CRL, the delta CRL, ACME nonces and sign-in
  attempt counters, all safe to lose. The connection string is still `ConnectionStrings__cache`.

Do not swap a Redis 8 image back in: it would put a copyleft or source-available server into the
distributed images.

## How requests flow

- The web UI and `qca` call the API with bearer tokens. The API validates the tokens locally against the identity provider's published signing keys (JWKS); it does not call the provider for every request.
- ACME and EST clients authenticate by protocol (signed JWS requests for ACME; HTTP Basic or a client certificate for EST), not by bearer token.
- API, ACME, EST and the queue consumer share one SQLite database and one encryption key ring. Approved requests are signed by the queue consumer.

## The data volume

Everything that matters lives under one directory, `/data` inside the containers:

```
/data/certificate-requests.db       application database
/data/CaData/                       CA key material and certificates
/data/DataProtection-Keys/          encryption key ring (must persist)
/data/secret-storage/               key that wraps the key ring
/data/audit-logs/*.clef             tamper-evident audit log
/data/identity/                     identity provider store (users, clients, roles, keys)
/data/recovery/                     status files written by the backup scripts
```

Private keys are encrypted at rest with the key ring and are never returned by list endpoints. The CA signing key and the key ring are the two things to protect and back up.

## Sizing and limits

- Run exactly **one** of each service. Qertum is not scale-out: the services share one SQLite file and in-process channels. Redundancy comes from backups, not from running more copies.
- Single container: one failure domain, intended for small installations and labs.
- Multi container: still one host and one volume, but ACME and EST can be exposed without exposing the API, identity or web UI.

## Choosing a deployment

| | Single container | Multi container |
|---|---|---|
| Containers | 1 (all services plus Valkey inside) | 7 (one per service, plus Valkey) |
| ACME | yes | yes |
| EST | **no** | yes |
| Expose ACME without exposing the UI/API | no (separate ports, one container) | yes |
| Effort | lowest | moderate |

Both use the same `/data` layout, so a volume can move from one to the other. See [Multi Container](/Qertum/qertum/wiki/v1.3.0/Multi-Container#moving-from-the-single-container).

## Identity

The built-in identity service is fine for small installs. To use your own provider (Keycloak, Entra ID, and so on), point the API at its issuer URL and make its tokens carry the claims Qertum needs: `iss`, `aud`, `sub`, a name, roles and scopes. Requiring a second factor for the most sensitive operations (private-key download, CA changes, bulk operations) additionally needs `acr` and `auth_time` claims and an external provider that can emit them.
