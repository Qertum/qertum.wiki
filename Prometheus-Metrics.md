> Development documentation, ahead of the releases. Newest release: **1.1.0**. See [Versions](Versions) for the documentation of a release.

# Prometheus Metrics

Qertum can send its metrics straight to Prometheus. There is no `/metrics` page to scrape. Each Qertum process **pushes** its metrics to Prometheus's OTLP receiver, a feature of Prometheus 3.x that is off by default. Qertum opens no extra port for this, so nothing new is reachable from outside.

You need:

- **Prometheus 3.x** with the OTLP receiver turned on (below). Tested with Prometheus 3.16.0.
- One setting in Qertum: `OTEL_EXPORTER_OTLP_METRICS_ENDPOINT`.

Only metrics are sent. Traces and logs stay in Qertum, because Prometheus does not accept them.

## 1. Turn on the receiver in Prometheus

Start Prometheus with `--web.enable-otlp-receiver`. Without the flag, Prometheus answers every push with `404` and the message `otlp write receiver needs to be enabled with --web.enable-otlp-receiver`.

No other Prometheus setting is needed: the push carries the process name as `job`. Your `prometheus.yml` needs no scrape job for Qertum.

Compose example, run beside Qertum on the same Docker network:

```yaml
services:
  prometheus:
    image: prom/prometheus:v3.16.0
    command:
      - --config.file=/etc/prometheus/prometheus.yml
      - --web.enable-otlp-receiver
    volumes:
      - prometheus-data:/prometheus
    # Publish only to this machine. The receiver accepts writes from anyone who can reach it.
    ports: ["127.0.0.1:9090:9090"]

volumes:
  prometheus-data:
```

- **Single container:** add the service to the compose project that runs Qertum, so both share its default network.
- **Multi-container:** add `networks: [qertum]` to the Prometheus service, so the Qertum containers can reach it by name.

## 2. Point Qertum at it

Set one variable in the `.env` file next to the compose file:

```text
OTEL_EXPORTER_OTLP_METRICS_ENDPOINT=http://prometheus:9090/api/v1/otlp/v1/metrics
```

Both compose files pass it to Qertum, and it is empty (off) until you set it. In the single container every process inside sends its own metrics; in multi-container every container does. Recreate the containers after setting it (`docker compose up -d`). If you run Qertum without these compose files, set the variable on every Qertum container.

Optional settings:

| Variable | Default | Meaning |
|---|---|---|
| `OTEL_EXPORTER_OTLP_METRICS_ENDPOINT` | unset | The full receiver address, path included. Unset: no metrics are sent |
| `OTEL_EXPORTER_OTLP_METRICS_HEADERS` | unset | Headers sent with each push, `name=value`, comma separated. Used for authentication (below) |
| `OTEL_EXPORTER_OTLP_METRICS_PROTOCOL` | `http/protobuf` | Prometheus accepts only `http/protobuf`. `grpc` exists for other receivers; any other value stops the process at start |
| `OTEL_METRIC_EXPORT_INTERVAL` | `60000` | Milliseconds between pushes |

Leave `OTEL_SERVICE_NAME` unset. Each process then reports its own name, and those names become the `job` label:

| Process | `job` |
|---|---|
| Web UI | `webfrontend` |
| Identity | `identityservice` |
| API | `apiservice` |
| ACME | `acmeservice` |
| EST (multi-container only) | `estservice` |
| Queue consumer | `queueconsumer` |

The single container sets these names itself even if `OTEL_SERVICE_NAME` is set. In multi-container, a value in the shared environment block would give every container the same name.

Set either this or `OTEL_EXPORTER_OTLP_ENDPOINT`, not both. `OTEL_EXPORTER_OTLP_ENDPOINT` sends every signal to an OpenTelemetry collector, and the collector then feeds Prometheus.

## 3. Secure the receiver

Anyone who can reach the receiver can write data into your Prometheus. Do one of these:

- **Keep port 9090 unpublished**, or publish it on `127.0.0.1` only as in the example. Qertum reaches Prometheus over the Docker network.
- **Turn on basic auth (and TLS) in Prometheus** with a [web configuration file](https://prometheus.io/docs/prometheus/latest/configuration/https/) (`--web.config.file`). Then send the credentials from Qertum:

  ```text
  OTEL_EXPORTER_OTLP_METRICS_HEADERS=Authorization=Basic <base64 of user:password>
  ```

  Make the value with `printf 'user:password' | base64`. Put the line in your `.env` file; both compose files pass it through, so the password stays out of the compose file. With TLS on, the endpoint starts with `https://`.

## 4. Check it works

Wait one push interval (one minute by default), then run this query in Prometheus:

```promql
count by (job) ({job=~".+"})
```

Every Qertum process should appear in the result. If one is missing:

| Symptom | Cause |
|---|---|
| Nothing arrives, Prometheus logs nothing | Qertum cannot reach the address: check the host name, port and Docker network |
| Prometheus answers `404` | The receiver flag is off, or the endpoint lacks the path `/api/v1/otlp/v1/metrics`: Qertum uses the address exactly as given |
| Prometheus answers `401` | Basic auth is on and the header is missing or wrong |
| One process missing | That process is not running, or its container lacks the variable |

## Metric names

Prometheus turns each dot into an underscore, adds the unit (`_seconds`), and adds `_total` to counters. Tags become labels the same way (`certificate.type` becomes `certificate_type`).

| Qertum metric | In Prometheus | Reported by |
|---|---|---|
| `ca.queue.depth` | `ca_queue_depth` | `queueconsumer` |
| `ca.certificate.issued_total` | `ca_certificate_issued_total` | `queueconsumer` |
| `ca.certificate.issue_duration` | `ca_certificate_issue_duration_seconds_bucket`, `_sum`, `_count` | `queueconsumer` |
| `ca.certificate.issue_errors` | `ca_certificate_issue_errors_total` | `queueconsumer` |
| `ca.certificates.active`, `.expired`, `.revoked` | `ca_certificates_active`, `ca_certificates_expired`, `ca_certificates_revoked` | `queueconsumer` |
| `ca.certificate.revocations` | `ca_certificate_revocations_total` | `queueconsumer` |
| `ca.webhook.deliveries` | `ca_webhook_deliveries_total` | `queueconsumer` |
| `ca.background_job.failures` | `ca_background_job_failures_total` | `queueconsumer` |
| `ca.crl.age` | `ca_crl_age_seconds` | `queueconsumer` |
| `ca.certificates.expiring` | `ca_certificates_expiring` | `queueconsumer` |
| `ca.acme.orders` | `ca_acme_orders_total` | `acmeservice` |
| `ca.acme.challenges` | `ca_acme_challenges_total` | `acmeservice` |
| `ca.est.enrollments` | `ca_est_enrollments_total` | `estservice` |

.NET runtime metrics (`dotnet_*`), outgoing HTTP metrics (`http_client_*`), and in the web-facing processes ASP.NET Core metrics (`http_server_*`, `aspnetcore_*`) arrive as well. Each process also sends a `target_info` series with every push.

Write rules per `job`, not per `instance`. In multi-container, `instance` is a random id that changes each time a container starts; the single container sends no `instance` label.

## Alert rules

Replace `<CrlValidityHours>` with the CRL validity in hours, set in the web UI under *Settings* (the default is 24).

| Alert | PromQL | Why |
|---|---|---|
| CRL getting old | `max(ca_crl_age_seconds) > 0.75 * <CrlValidityHours> * 3600` | The refresh runs at half the validity. Page when the factor reaches 1 |
| Background job gave up | `sum by (job_type) (increase(ca_background_job_failures_total{outcome="failed"}[15m])) > 0` | A failing `CrlRefresh` leads to the alert above; a failing `AutoRenewal` leads to expiries |
| Certificates about to expire | `max(ca_certificates_expiring) > 0`, held for your renewal lead time | Auto-renewal is off, failing or waiting for approval |
| Signer failing | `sum(rate(ca_certificate_issue_errors_total[5m])) > 0`, held for 10 minutes | Requests are retried, then rejected |
| Queue stuck | `max(ca_queue_depth) > 0 unless sum(increase(ca_certificate_issued_total[15m])) > 0`, held for 15 minutes | The consumer is stuck. `unless` also fires when nothing has been issued since the consumer started, which `and ... == 0` would miss |
| Notification lost | `sum by (channel) (increase(ca_webhook_deliveries_total{outcome="failed"}[15m])) > 0` | A receiver, mailbox or Slack channel lost an event for good (`channel` = `webhook`, `email`, `slack`) |
| Revocation not reaching the CRL | `sum(increase(ca_certificate_revocations_total{outcome="error"}[15m])) > 0` | It is retried every cycle |
| EST server fault | `sum(increase(ca_est_enrollments_total{outcome="error"}[15m])) > 0` | 4xx outcomes are client problems; this is not |
| ACME validation failures | `sum by (failure) (increase(ca_acme_challenges_total{outcome="failed"}[15m]))` above your usual level | Usually a client or DNS problem: open a ticket, don't page |
| Process stopped sending | `absent_over_time(target_info{job="queueconsumer"}[5m])`, one rule per `job` | A stopped process sends nothing, so its other alerts go quiet too |

Two limits:

- A pushed counter starts when its first event happens. `increase()` cannot see that first value, so a single event right after a process starts can be missed. The gauges and the "process stopped" rule are not affected.
- The gauges come from the queue consumer only. The "process stopped" rule for `queueconsumer` is the one that catches a silent CA.
