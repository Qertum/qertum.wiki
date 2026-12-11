> Documentation for Qertum **1.2.0**. [Latest documentation](/Qertum/qertum/wiki/Home) · [All versions](/Qertum/qertum/wiki/Versions)

# CLI: Deployment Tracking

Where issued certificates are installed: what the CA observed, what installation agents reported, what the endpoint probe found, and where that is on a map. The web UI shows the same on each certificate's page and on the deployment map ([Managing Certificates](/Qertum/qertum/wiki/v1.2.0/Web-UI-Managing-Certificates)).

## A certificate's sightings

| Command | What it does | Needs |
|---|---|---|
| `qca cert observations <id>` | Where it was seen: the address an ACME validation reached, the EST peer that enrolled it, downloads, where the probe found it served, and installs reported by the target (marked reported). Each address is placed at a site or a city | `certificates.view` |
| `qca cert acknowledge <id> --fingerprint <sha256> --name <name> --address <ip>` | Report that the service at the address answers for the name with this certificate; for targets the probe cannot reach | `deployments.report`, and owner or admin |

An observation is a sighting, not proof the certificate is installed there. Only a probe result or a reported install counts as deployed (for the dashboard and the "renewal not deployed" notice). Rows older than the retention period are removed.

## Endpoint probe

When switched on, the CA makes outbound TLS connections to the names in its issued certificates, only inside the networks an administrator allowed, and records which certificate each endpoint serves.

| Command | What it does | Needs |
|---|---|---|
| `qca probe settings show` | On or off, allowed networks, names and ports | `settings.edit` or admin |
| `qca probe settings set --enabled on\|off [--network <cidr>]... [--name <name\|.suffix>]... [--port N]...` | Replace them all: an option left out empties its list | admin |
| `qca cert probe show <id>` | Per name, address and port: Current, Stale, Other, Unreachable or NotAllowed, and why a certificate is not probed | `certificates.view` |
| `qca cert probe history <id> [--page]` | How the results changed, newest first | `certificates.view` |
| `qca cert probe now <id>` | Queue a probe now instead of waiting for the schedule | requester or `certificates.manage` |
| `qca cert probe exclude <id> on\|off` | Set or clear "never probe" (kept by renewals) | requester or `certificates.manage` |

```bash
qca probe settings set --enabled on --network 10.0.0.0/8 --name .corp.example --port 443
qca cert probe now <id>
qca cert probe show <id>
```

## Sites, geolocation and the map

| Command | What it does | Needs |
|---|---|---|
| `qca sites list`, `qca sites show <id>` | Sites with their coordinates and ranges | `certificates.view` |
| `qca sites create --name --lat --lon --range <cidr>...` | A site: an observed address inside one of its ranges is shown at that site (the most specific range wins) | admin |
| `qca sites update <id> --name --lat --lon --range...` | Replace the whole site, every range included | admin |
| `qca sites delete <id> [--yes]` | Delete it; addresses it placed become unlocated | admin |
| `qca geolocation show` | Whether the CA has its embedded geolocation database, how old it is, and the attribution | `certificates.view` |
| `qca map list [--state stale\|unreachable\|current\|observed] [--issuer <id>] [--template <key>] [--owner-team <team>]` | The places of the web UI's deployment map, one row per site or city, with the count per state | `certificates.view` |

```bash
qca sites create --name "HQ" --lat 60.17 --lon 24.94 --range 10.0.0.0/8 --range fd00::/8
qca map list --state stale
```

An address no site holds is placed by the IP geolocation database built into the images (DB-IP Lite, city level), for public addresses only: `qca cert observations` shows `City, CC`. Private and other internal addresses are never looked up, and no lookup leaves the CA. Country is reliable; the city is approximate, a cloud address resolves to the provider's region, and an anycast or CDN address says nothing about where the server is.
