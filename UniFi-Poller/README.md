# UniFi Poller Dashboards for OpenObserve

Six dashboards for a UniFi network, built on the Prometheus metrics from [unpoller](https://github.com/unpoller/unpoller).
They are converted from the unpoller project's Prometheus dashboards on grafana.com (IDs 11310 to 11315), with the same
panels and metric names, adapted to OpenObserve.

## Dashboard Overview

| Dashboard | Panels | Focus Area | Key Metrics |
|-----------|--------|------------|-------------|
| **UniFi Poller Client Insights** | 21 | Wireless and wired clients | Signal (RSSI and signal), rates, retries, roam count, satisfaction, connection quality |
| **UniFi Poller Client DPI** | 19 | Traffic by application and category | Bytes and packets per client and per category (needs DPI, see below) |
| **UniFi Poller Network Sites** | 14 | Site overview | Device counts by type, stations, uplink uptime, data transfer, VPN users |
| **UniFi Poller USW Insights** | 14 | Switches and ports | Port traffic, errors and drops, device health, port details |
| **UniFi Poller USG Insights** | 17 | Gateways | WAN throughput, packets, multicast, drops and errors, speed tests, load average |
| **UniFi Poller UAP Insights** | 26 | Access points | Radio channel utilization, VAP traffic, client signal and quality, CPU and memory |

## Features

- **Site, controller and device filters** at the top of every dashboard. The other filters follow from them.
- **Per-client and per-category breakdowns** in the DPI dashboard.
- **Radio and band views** (2.4 GHz and 5 GHz) in the access point dashboard.
- **Tables last.** Device, access point and port tables sit below the charts.

## Prerequisites

- unpoller v5.10.2 or later. Earlier releases miss the WiFi metrics on UniFi Network 11 ([unpoller issue 1155](https://github.com/unpoller/unpoller/issues/1155)).
- unpoller with the Prometheus output enabled and the namespace set to `unpoller`. The dashboards query `unpoller_*`.
- A collector that scrapes unpoller and sends the metrics to OpenObserve. The collector must send them as metric streams.
- A read-only account on the UniFi controller for unpoller. A local View Only account is enough.

### Metrics endpoint

Minimal unpoller configuration for these dashboards:

```ini
[prometheus]
  disable = false
  http_listen = "0.0.0.0:9130"
  namespace = "unpoller"
```

The controller URL and the account come from the environment, not from this file:

```
UP_UNIFI_DEFAULT_URL=https://<controller>
UP_UNIFI_DEFAULT_USER=<read-only user>
UP_UNIFI_DEFAULT_PASS=<password>
```

### DPI (optional)

The Client DPI dashboard shows data only when DPI collection is on, in two places: on the UniFi controller, and in
unpoller with `UP_UNIFI_DEFAULT_SAVE_DPI=true`. Without it, the DPI panels and the Client variable stay empty.

## Import

1. In OpenObserve, open **Dashboards** and choose a folder, for example `unpoller`.
2. Click **Import**, select one `.dashboard.json` file, and save.
3. Set **Controller** and **Site** at the top of the dashboard. The other filters then fill in.

## Known Limits

- Grafana repeats (one panel per variable value) are reduced to one copy. Panels that repeat per client or per category
  use the first value.
- Grafana-only variables are replaced with fixed values: the query range is `5m`, and the identifier is always `name`
  (not `mac`).
- Some panels query metrics that were not present in the OpenObserve metric streams when these dashboards were checked:
  `unpoller_client_dpi_*` and `unpoller_site_dpi_*` (need DPI, see above). Those panels show no data until the metrics appear.
- LAN and PoE panels were removed, because the `unpoller_device_lan_*` and `unpoller_device_port_poe_*` metrics were not
  present in the metric streams when these dashboards were checked.
- These dashboards have not yet been imported into a running OpenObserve. Check each dashboard on import.

## Credits

Panels, queries and layout come from the unpoller project's Prometheus dashboards on grafana.com.
