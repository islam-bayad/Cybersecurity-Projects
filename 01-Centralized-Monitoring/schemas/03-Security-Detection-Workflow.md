
# Security Detection Workflow

This diagram illustrates how system events and network traffic are monitored and analyzed using Wazuh and Suricata.

```mermaid
flowchart TB
    A["Security Monitoring Sources"]

    A --> B["System & Host Events"]
    A --> C["Network Traffic"]

    B --> D["Wazuh"]
    C --> E["Suricata"]

    D --> F["Security Event Detection"]
    E --> G["Network Threat Detection"]

    F --> H["Security Analysis"]
    G --> H
```
