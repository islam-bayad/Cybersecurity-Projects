
<div align="center">

# Secure Network Infrastructure

### Network Segmentation, Firewall Configuration & Centralized Authentication

<img src="https://img.shields.io/badge/Proxmox_VE-Virtualization-E57000?style=for-the-badge&logo=proxmox&logoColor=white" />
<img src="https://img.shields.io/badge/FortiGate-Firewall-EE3124?style=for-the-badge&logo=fortinet&logoColor=white" />
<img src="https://img.shields.io/badge/Windows_Server-2022-0078D4?style=for-the-badge&logo=windows&logoColor=white" />
<img src="https://img.shields.io/badge/Kali_Linux-Security-557C94?style=for-the-badge&logo=kalilinux&logoColor=white" />

</div>

---

## 1. Project Overview

This project focuses on designing and implementing a secure virtualized network infrastructure using Proxmox VE, FortiGate Firewall, and Windows Server 2022.

The infrastructure separates the user network from the server network and uses centralized authentication and firewall security policies to control network access.

## 2. Project Objectives

- Design a virtualized network environment.
- Separate users and servers into different network segments.
- Configure firewall policies to control network traffic.
- Implement centralized user management.
- Configure centralized authentication using NPS and RADIUS.
- Test network connectivity and security.

## 3. Laboratory Environment

| Component | Technology |
|---|---|
| Virtualization | Proxmox VE |
| Firewall | FortiGate |
| Server | Windows Server 2022 |
| Directory Service | Active Directory |
| Authentication | NPS / RADIUS |
| Security Testing | Kali Linux |
| Client | Windows Client |

## 4. Network Architecture

The laboratory consists of two main network segments:

- **User Network:** Contains client devices and Kali Linux.
- **Server Network:** Contains Windows Server and network services.

FortiGate acts as the central firewall between these networks. It manages routing and controls communication according to configured security policies.

## 5. Implementation

### 5.1 Virtualization with Proxmox VE

Proxmox VE is used to create and manage the virtual machines required for the laboratory environment.

### 5.2 Windows Server 2022

Windows Server provides the central services required for managing users and network resources.

### 5.3 Active Directory

Active Directory is used to organize and manage domain users and computers from a centralized location.

### 5.4 NPS / RADIUS Authentication

Network Policy Server (NPS) provides centralized authentication through the RADIUS protocol, allowing network access requests to be evaluated according to defined policies.

### 5.5 Network Segmentation

The infrastructure is divided into two separate networks: the user network and the server network. This separation helps limit unnecessary communication and improves network security.

### 5.6 FortiGate Firewall Configuration

FortiGate manages communication between the two network segments through firewall policies.

These policies determine which traffic is allowed and which traffic is denied.

## 6. Security Testing

Kali Linux is used to perform connectivity and network security tests.

The tests help verify:

- Network connectivity between authorized devices.
- Accessibility of network services.
- Firewall traffic filtering.
- Restrictions applied between network segments.

## 7. Key Results

The implemented infrastructure demonstrates:

- Successful separation of user and server networks.
- Controlled communication through firewall policies.
- Centralized user and computer management.
- Centralized authentication using NPS / RADIUS.
- Validation of network security and connectivity.

## 8. Tools & Technologies

- Proxmox VE
- FortiGate Firewall
- Windows Server 2022
- Active Directory
- Network Policy Server (NPS)
- RADIUS
- Kali Linux
- Windows Client

## 9. Learning Outcomes

Through this project, practical knowledge was gained in:

- Virtualization and virtual machine management.
- Network architecture and segmentation.
- Firewall configuration and access control.
- Windows Server administration.
- Centralized authentication.
- Network connectivity and security testing.

## 10. Disclaimer

This project is documented for educational purposes and is based on a controlled laboratory environment.


# Project Screenshots

Selected figures extracted from the project report to document the laboratory implementation.

| File | Description |
|---|---|
| `01-proxmox-kali-vm-console.png` | Kali Linux virtual machine console in Proxmox VE. |
| `02-nps-active-directory-registration.png` | Registering NPS in Active Directory. |
| `03-nps-radius-client.png` | Adding FortiGate as an NPS RADIUS client. Sensitive address fields are concealed. |
| `04-kali-connectivity-test.png` | Kali Linux connectivity test. Network addressing is concealed. |
| `05-fortigate-firewall-policy.png` | Example FortiGate firewall deny policy. |
| `06-active-directory-service-policy.png` | FortiGate policy allowing required Active Directory services. |
| `07-successful-domain-authentication.png` | Successful sign-in using a domain account. The account identifier has been anonymized. |
| `08-blocked-web-access-from-kali.png` | Web access attempt from Kali Linux blocked by the firewall. IP addresses have been anonymized. |

**Privacy note:** Sensitive network addressing and authentication details have been concealed where visible. These images are documentation excerpts from the project report, not newly performed tests.
