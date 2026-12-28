# Dell Hardware Exporter

The linux/amd64 image collects Dell OMSA, SMART and IPMI metrics, Proxmox and
iDRAC syslog, and hardware exporter logs. Alloy also accepts OTLP metrics,
logs, and traces on TCP ports 4317 (gRPC) and 4318 (HTTP). OpenObserve receives
metrics via Prometheus remote write and logs and traces via OTLP/HTTP at the
same organization URL. All signals use the same runtime credential file.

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
| `HOST_SYSLOG_BIND` / `HOST_SYSLOG_PORT` | Bind address and UDP port for RFC 5424 host syslog, default `127.0.0.1:5515` |
| `IDRAC_SYSLOG_PORT` / `IDRAC_SYSLOG_FORMAT` | UDP iDRAC listener, default port `5514` and `rfc5424`. Set `rfc3164` for devices using BSD syslog |

The Proxmox Corekit plugin provides the required device mounts and secret
files. For local build validation, run `docker build --platform linux/amd64 docker`.
The build checks Alloy configuration without accessing OpenObserve. Only the
production workflow publishes to GHCR, using the workflow's built-in
`GITHUB_TOKEN` for registry authentication. It keeps a commit tag for
traceability. When ready for cutover, dispatch the workflow on `prod` with
`promote_latest` enabled. It selects the current production build
automatically. Corekit pulls `latest` during install and records the verified
local image automatically.

On the Proxmox host, use Alloy's loopback `http://127.0.0.1:12345/-/ready` and
`/metrics` endpoints for local diagnostics. Check sample delivery in OpenObserve
by querying fresh hardware and OTLP samples for the expected `proxmox_host`.
Check logs and traces in the `proxmox_telemetry` stream for each signal.
Syslog records carry `log_source` and the available syslog hostname and app
attributes. OMSA and collector log files under
`/var/log/dell-hardware-exporter/` are tailed for new entries. Alloy's own
rotated log stays local so export failures cannot feed back into the queue.

## License

Original work in this repository is licensed under the
[GNU Affero General Public License, version 3 only](LICENSE) (`AGPL-3.0-only`).
Third-party materials and files with separate license notices retain their own terms.
