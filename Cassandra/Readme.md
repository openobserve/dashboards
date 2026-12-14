# Apache Cassandra

Import **Apache Cassandra.dashboard.json** from the OpenObserve Dashboards page.
The **Cluster** tab shows scrape availability, Cassandra operation mode, disk
load, pending compactions, dropped mutations and hints written. **Table latency**
shows the node-local p50 and p99 for reads and writes in milliseconds. Use the
keyspace selector to narrow the table series.

## Collect the metrics

1. Place the supplied [JMX Exporter rules](./jmx-exporter.yaml) and the Prometheus
   JMX Exporter Java agent on each Cassandra node. Add the agent to the Cassandra
   JVM options, using paths readable by the Cassandra process, then restart the
   node. For example:

   ```text
   -javaagent:/opt/jmx/jmx_prometheus_javaagent.jar=9404:/opt/jmx/jmx-exporter.yaml
   ```

2. Scrape each node's exporter with a Prometheus job named `cassandra`. Use the
   node addresses as targets so that the `instance` label identifies the node.
   Configure [Prometheus remote write](https://openobserve.ai/docs/ingestion/metrics/prometheus/)
   to send these metrics, including Prometheus's own `up` series, to OpenObserve.

   ```yaml
   scrape_configs:
     - job_name: cassandra
       scrape_interval: 30s
       static_configs:
         - targets: ["cassandra-1:9404", "cassandra-2:9404"]
   ```

3. Generate reads and writes against a table, select its keyspace, and check
   both latency panels for each operation. The five-minute rate panels need at
   least two scrapes. A healthy idle cluster can report zero dropped mutations
   and zero hints.

Scrape availability measures the path from Prometheus to the node's exporter.
The operation-mode panel shows Cassandra's own state while the node can be
scraped. Latency percentiles are reported separately for each node and table.
