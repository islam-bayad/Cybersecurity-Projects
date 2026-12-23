
# Penetration Testing Workflow

This diagram illustrates the manual penetration testing process conducted against the vsftpd 2.3.4 FTP service, from reconnaissance to reporting.

```mermaid
flowchart TB
    A["Target System"]
    B["Reconnaissance"]
    C["Port Scanning"]
    D["FTP Service Identification"]
    E["vsftpd 2.3.4"]
    F["Vulnerability Analysis"]
    G["Manual Exploitation"]
    H["Results & Evidence"]
    I["Security Assessment Report"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
```
