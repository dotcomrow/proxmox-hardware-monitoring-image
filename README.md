# Dell Hardware Exporter

The linux/amd64 image collects Dell OMSA, SMART and IPMI metrics. Alloy scrapes
the hardware metrics and receives OTLP metrics on TCP ports 4317 (gRPC) and
4318 (HTTP). Both paths use Prometheus remote write to OpenObserve.

## Runtime configuration

| Setting | Value |
| --- | --- |
| `OPENOBSERVE_REMOTE_WRITE_URL` | Full HTTPS URL ending in `/api/<org>/prometheus/api/v1/write` |
| `OPENOBSERVE_USERNAME` | Dedicated OpenObserve service account identifier for Basic auth |
| `OPENOBSERVE_TOKEN_FILE` | Read-only token file mounted into the container, default `/run/omsa-secrets/openobserve-token` |
| `OPENOBSERVE_CA_FILE` | Path to a mounted PEM CA bundle for a private endpoint, or leave unset to use system trust |
| `PROXMOX_METRICS_INSTANCE` | Stable, unique Proxmox hostname. Sets the hardware `instance` label and the `proxmox_host` label on both paths |
| `ALLOY_STORAGE_PATH` | Write-ahead log directory, default `/var/lib/alloy`. Mount a dedicated host directory here to retain the queue across container replacement |
| `OTLP_GRPC_PORT` / `OTLP_HTTP_PORT` | Receiver port overrides |

The Proxmox Corekit plugin provides the required device mounts and secret
files. For local build validation, run `docker build --platform linux/amd64 docker`.
The build checks Alloy configuration without accessing OpenObserve. Only the
production workflow publishes to GHCR, using the workflow's built-in
`GITHUB_TOKEN` for registry authentication. It publishes `sha-<full-commit>`
first. After host rollout, manually dispatch the production workflow with
`promote_latest` to update `latest` to that published artifact.

On the Proxmox host, use Alloy's loopback `http://127.0.0.1:12345/-/ready` and
`/metrics` endpoints for local diagnostics. Check sample delivery in OpenObserve
by querying fresh hardware and OTLP samples for the expected `proxmox_host`.
Alloy, OMSA, Fluent Bit, and the collectors log under
`/var/log/dell-hardware-exporter/` with daily rotation.

## Optional iDRAC and host syslog

Set `ENABLE_SYSLOG_FORWARDING=true` to run Fluent Bit on UDP port 5514 by
default. Provide `GCP_PROJECT_ID` and mount the service-account JSON read-only
at `GOOGLE_APPLICATION_CREDENTIALS`. Override `SYSLOG_PORT`, `SYSLOG_MODE`,
`GCP_LOG_NAME`, or `GCP_RESOURCE` when needed. Fluent Bit sends these logs to
Google Cloud Logging under `idrac-syslog` by default.
