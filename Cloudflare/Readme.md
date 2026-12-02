# Cloudflare Logpush

Import `Cloudflare.dashboard.json` under **Dashboards > Import**. The HTTP traffic, Firewall blocks and DNS tabs query separate log streams, so you can use the tabs for the datasets you collect.

| OpenObserve log stream | Cloudflare dataset | Fields to include in the Logpush job |
| --- | --- | --- |
| `cloudflare_http_requests` | [HTTP requests](https://developers.cloudflare.com/logs/logpush/logpush-job/datasets/zone/http_requests/) | `EdgeStartTimestamp`, `EdgeResponseStatus`, `CacheCacheStatus`, `ClientCountry`, `ClientIP` |
| `cloudflare_firewall_events` | [Firewall events](https://developers.cloudflare.com/logs/logpush/logpush-job/datasets/zone/firewall_events/) | `Datetime`, `Action`, `RuleID`, `ClientCountry`, `ClientIP` |
| `cloudflare_dns_logs` (optional) | [DNS logs](https://developers.cloudflare.com/logs/logpush/logpush-job/datasets/zone/dns_logs/) | `Timestamp`, `ResponseCode` |

Forward one JSON record per event to the corresponding stream. Configure the forwarder to map the dataset's event time to OpenObserve's `_timestamp` in microseconds so delayed Logpush batches appear in their original time window. The queries use OpenObserve's lowercase column names for the original Logpush fields.

**HTTP traffic** counts received requests and ranks edge response codes, countries and client IPs. Cache hits (%) is the percentage of received HTTP records with `CacheCacheStatus = hit`, including misses and bypasses in the denominator.

**Firewall blocks** counts events with `Action = block` by rule, country and IP. One request can produce multiple firewall events.

**DNS** shows query volume and the numeric DNS response codes. Select a time range that includes the ingested events.

![HTTP traffic tab with sample Logpush records](overview.png)
