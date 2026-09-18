# kafka_dashboard_grafana_query

Kafka JVM heap formula notes for Grafana and Kibana Lens, plus a Grafana dashboard folder.

## Layout

```
docs/kibana_dashboard_query.md
docs/grafana_dashboard_query.md
kafka-dashboard-grafana/    # Grafana dashboard assets
GROUP.md
README.md
```

Working Lens pattern:

```
last_value(`prometheus.jvm_memory_bytes_used.value`, kql='prometheus.labels.area: "heap"')
/
last_value(`prometheus.jvm_memory_bytes_max.value`, kql='prometheus.labels.area: "heap"') ?? 0
```

---

See [GROUP.md](GROUP.md) for sibling repositories. Catalog: https://github.com/nwlterry/nwlterry
