
# Secure Network Architecture

This diagram illustrates the secure network infrastructure deployed using Proxmox VE, FortiGate, Windows Server, Active Directory, NPS/RADIUS, and Kali Linux.

```mermaid
flowchart TB
    P["Proxmox VE<br/>Virtualization Platform"]

    P --> F["FortiGate Firewall"]
    
    F --> C["Client Network"]
    F --> S["Server Network"]

    C --> W["Windows Client"]
    C --> K["Kali Linux<br/>Security Testing"]

    S --> AD["Windows Server 2022"]
    AD --> A["Active Directory"]
    AD --> N["NPS / RADIUS"]

    W --> A
    W --> N
```
