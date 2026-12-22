# HashiCorp Vault Dashboard for OpenObserve

OpenObserve dashboard for HashiCorp Vault. It pulls from Vault's Prometheus metrics endpoint and JSON audit logs across 3 tabs (27 panels).

## Prerequisites

- HashiCorp Vault with Prometheus telemetry enabled (`prometheus_retention_time` set in `telemetry`)
- Metrics sent to OpenObserve via Prometheus remote write or OTLP
- Vault JSON audit logs ingested into a logs stream named `vault_audit`

## Setup

### 1. Enable Vault Telemetry

Add a `telemetry` block to your `vault.hcl`:

```hcl
telemetry {
  prometheus_retention_time = "30s"
  disable_hostname          = true
}
```

### 2. Scrape Metrics into OpenObserve

Point Prometheus at `/v1/sys/metrics?format=prometheus` with a token that can read `sys/metrics` and remote-write to OpenObserve:

```yaml
scrape_configs:
  - job_name: vault
    metrics_path: /v1/sys/metrics
    params:
      format: ["prometheus"]
    bearer_token: "<vault-metrics-token>"
    static_configs:
      - targets: ["127.0.0.1:8200"]

remote_write:
  - url: "http://<openobserve-host>:5080/api/default/prometheus/api/v1/write"
    basic_auth:
      username: "<openobserve-user>"
      password: "<openobserve-password>"
```

### 3. Ship JSON Audit Logs

Turn on a file audit device in Vault:

```bash
vault audit enable file file_path=/vault/logs/audit.log
```

Forward each JSON line to `POST /api/default/vault_audit/_json` using Fluent Bit, Vector or OpenTelemetry Collector. OpenObserve flattens nested keys with underscores automatically (`request.path` -> `request_path`, `request.operation` -> `request_operation`, `auth.display_name` -> `auth_display_name`).

## Expected Data

### Metrics

- `vault_core_unsealed`
- `vault_core_active`
- `vault_token_count`
- `vault_expire_num_leases`
- `vault_core_handle_request` (`quantile="0.5"`, `"0.9"`, `"0.99"`) and `vault_core_handle_request_count`
- `vault_core_handle_login_request` (`quantile="0.5"`, `"0.9"`, `"0.99"`) and `vault_core_handle_login_request_count`
- `vault_token_create_count` and `vault_token_lookup_count`
- `vault_barrier_get` (`quantile="0.99"`), `vault_barrier_get_count`, `vault_barrier_put` (`quantile="0.99"`) and `vault_barrier_put_count`
- `vault_runtime_alloc_bytes` and `vault_runtime_num_goroutines`

### Audit Logs (`vault_audit`)

- `_timestamp`
- `type` (`request` or `response`)
- `request_operation`
- `request_path`
- `request_remote_address`
- `auth_display_name`
- `response_auth_display_name`
- `error`

## What's Included

- **Overview**: seal status, active leader, active tokens, active leases, core and login request rates, request latency (P50/P90/P99), auth successes vs. failures, secret read/write volume, top audit paths and recent audit errors.
- **Auth & Tokens**: successful vs. failed login counts, token create/lookup rates, active tokens and leases over time, login latency (P50/P90/P99), failed logins by path and token create vs. lookup rate.
- **Secrets, Storage & Audit**: total audit events, audit error count, heap memory, active goroutines, storage barrier read/write rate and P99 latency, events by operation, top identities by audit volume and recent audit log events.

## Import

1. Download `hashicorp-vault.dashboard.json`.
2. Open **Dashboards** in OpenObserve and click **Import**.
3. Pick `hashicorp-vault.dashboard.json` and import it.

## Screenshots

### Overview

![Overview top](./screenshots/overview1.png)
![Overview bottom](./screenshots/overview2.png)

### Auth & Tokens

![Auth & Tokens top](./screenshots/auth-tokens1.png)
![Auth & Tokens bottom](./screenshots/auth-tokens2.png)

### Secrets, Storage & Audit

![Secrets, Storage & Audit top](./screenshots/secrets-storage-audit1.png)
![Secrets, Storage & Audit bottom](./screenshots/secrets-storage-audit2.png)
