
# Secure Network Architecture

This diagram illustrates the secure network infrastructure, including virtualization, network segmentation, firewall protection, centralized authentication, and security testing.

```mermaid
flowchart TB
    P["Proxmox VE<br/>Virtualization Platform"]

    P --> F["FortiGate Firewall<br/>Routing & Security Policies"]

    F --> CN
    F --> SN

    subgraph CN["Client Network"]
        direction TB
        WC["Windows Client"]
        K["Kali Linux<br/>Security Testing"]
    end

    subgraph SN["Server Network"]
        direction TB
        WS["Windows Server 2022"]
        AD["Active Directory<br/>Centralized Management"]
        NPS["NPS / RADIUS<br/>Authentication Service"]

        WS --> AD
        WS --> NPS
    end

    WC -->|"Authentication"| NPS
    NPS -->|"Identity Verification"| AD
    K -->|"Security Testing"| F
```
