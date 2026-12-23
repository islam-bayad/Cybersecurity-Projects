
# Data Collection & Monitoring Flow

This diagram illustrates how host metrics and system logs are collected and processed before being visualized in Grafana.

```mermaid
flowchart TB
    subgraph Metrics
        A["Host Metrics"]
        B["Node Exporter"]
        C["Prometheus"]
        A --> B --> C
    end

    subgraph Logs
        D["System / Container Logs"]
        E["Promtail"]
        F["Loki"]
        D --> E --> F
    end

    C --> G["Grafana"]
    F --> G
```
