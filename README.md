# kafka_dashboard_grafana_query

Notes and formula fixes for Kafka JVM heap panels in Grafana/Kibana Lens, plus a Grafana dashboard folder.

## Files

| File | Purpose |
| --- | --- |
| `kibana_dashboard_query.md` | Lens formula that was failing to parse, and a working `last_value` heap-used / heap-max expression with optional `$job` / `$instance` filters. |
| `grafana_dashboard_query.md` | Grafana query notes. |
| `kafka-dashboard-grafana/` | Grafana dashboard assets. |

Working Kibana Lens pattern from the notes:

```
last_value(`prometheus.jvm_memory_bytes_used.value`, kql='prometheus.labels.area: "heap"')
/
last_value(`prometheus.jvm_memory_bytes_max.value`, kql='prometheus.labels.area: "heap"') ?? 0
```
