Manual Penetration Testing of vsftpd 2.3.4

<p align="center">
  <img src="https://commons.wikimedia.org/wiki/Special:FilePath/Metasploit_logo_and_wordmark.svg" alt="Metasploit Logo" width="300"/>
</p><p align="center">
  <strong>FTP Backdoor Vulnerability Assessment & Exploitation</strong>
</p><p align="center">
  <img src="https://img.shields.io/badge/Platform-Kali%20Linux-blue?logo=kalilinux"/>
  <img src="https://img.shields.io/badge/Tool-Metasploit-2596CD"/>
  <img src="https://img.shields.io/badge/CVE-2011--2523-red"/>
  <img src="https://img.shields.io/badge/Status-Completed-success"/>
</p>---

1. Project Overview

This project demonstrates a manual penetration testing assessment of the vsftpd 2.3.4 FTP service, affected by a critical backdoor vulnerability identified as CVE-2011-2523.

The assessment was conducted in an isolated virtual laboratory using Kali Linux as the attacking machine and Metasploitable 2 as the target machine.

The main objective was to identify the vulnerable FTP service, configure the appropriate Metasploit exploit module, demonstrate successful exploitation, and evaluate the resulting security impact.

2. Project Objectives

- Identify the target FTP service and its version.
- Detect the known vulnerability affecting vsftpd 2.3.4.
- Understand and configure the corresponding Metasploit module.
- Perform controlled exploitation in a virtual laboratory.
- Verify the privileges obtained on the target system.
- Analyze the security risks and propose remediation measures.

3. Laboratory Environment

Attacking Machine

- Operating System: Kali Linux
- IP Address: "192.xxx.xxx.xxx"

Target Machine

- Operating System: Metasploitable 2
- IP Address: "192.xxx.xxx.xxx"
- FTP Service: vsftpd 2.3.4
- Target Port: 21

Virtualization & Networking

- Virtualization Platform: Oracle VirtualBox
- Network Configuration: Host-Only Network

4. Tools & Technologies

- Kali Linux: Penetration testing operating system.
- Metasploit Framework: Exploitation and security assessment framework.
- Nmap: Network discovery and service version detection.
- VirtualBox: Isolated virtual laboratory environment.

5. Methodology

The assessment followed a structured penetration testing workflow inspired by the PTES methodology.

Phase 1 – Reconnaissance

- Verify network connectivity between the attacker and target.
- Scan the target machine using Nmap.
- Identify the FTP service and its version.

Phase 2 – Metasploit Configuration

- Launch Metasploit Framework.
- Search for the vsftpd exploitation module.
- Load the appropriate exploit module.
- Configure the target IP address (RHOST).
- Select and configure the payload.
- Verify the module settings.

Phase 3 – Exploitation

- Execute the configured exploit.
- Establish an interactive shell session.
- Verify whether exploitation was successful.

Phase 4 – Post-Exploitation

- Identify the current user and privileges.
- Examine the target system's directory structure.
- Assess the potential exposure of sensitive system files.
- Close the established session properly.

6. Key Findings

The assessment successfully demonstrated the exploitation of the vulnerable vsftpd 2.3.4 service.

The main findings included:

- Successful exploitation through the Metasploit Framework.
- Establishment of an interactive shell session.
- Root-level access on the target machine.
- Demonstration of potential exposure of sensitive system information.

These findings highlight the critical security implications of deploying vulnerable and outdated software.

7. Security Recommendations

The following measures are recommended to mitigate similar risks:

1. Replace vulnerable vsftpd versions with secure, maintained releases.
2. Apply the principle of least privilege to FTP services.
3. Restrict unnecessary network access using firewall rules.
4. Verify software package integrity and authenticity.
5. Deploy an Intrusion Detection/Prevention System (IDS/IPS).
6. Regularly perform vulnerability assessments and security audits.

8. Academic Context

- Project Type: Individual Academic Project
- Field: Computer Networks & Cybersecurity
- Focus: Network Security, Vulnerability Assessment, Manual Penetration Testing and Exploitation.

This project provided practical experience in identifying known vulnerabilities, understanding exploitation mechanisms, analyzing security risks, and documenting penetration testing procedures.

9. Disclaimer

This project was conducted strictly for educational purposes within an isolated virtual laboratory using intentionally vulnerable systems.

All testing activities were performed in an authorized environment. Unauthorized access to systems or networks is strictly prohibited.

---

<p align="center">
  <strong>Cybersecurity Projects | Learning • Testing • Securing</strong>
</p>


## Screenshots & Evidence

### 1. Lab Environment
![Lab Environment](screenshots/01-lab-environment.png)

### 2. Nmap Scan
![Nmap Scan](screenshots/02-nmap-scan.png)

### 3. Metasploit Startup
![Metasploit Startup](screenshots/03-metasploit-startup.png)

