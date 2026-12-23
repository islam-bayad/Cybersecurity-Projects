
# System Architecture

This diagram illustrates the main infrastructure and monitoring components of the centralized monitoring and intrusion detection platform.

```mermaid
flowchart TB
    A["Ubuntu 24.04 Host"]
    B["Docker Environment"]
    C["Monitoring & Security Components"]

    A --> B
    B --> C

    C --> P["Prometheus"]
    C --> G["Grafana"]
    C --> N["Node Exporter"]
    C --> L["Loki"]
    C --> PT["Promtail"]
    C --> W["Wazuh"]
    C --> S["Suricata"]
```
