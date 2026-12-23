
# Network Configuration and Testing Commands

This document contains the main commands used in the Secure Network Infrastructure project.

The commands are organized into two main sections:
- FortiGate Firewall Configuration
- Kali Linux Network Testing

All IP addresses are represented using placeholders to protect the original laboratory network information.

---

## 1. FortiGate Firewall Configuration

### 1.1 Network Interface Configuration

The following commands configure the two FortiGate network interfaces used to separate the user network from the server network.

```bash
config system interface

edit port2
set ip 192.xxx.xxx.xxx/24
set allowaccess ping https ssh http
next

edit port3
set ip 192.xxx.xxx.xxx/24
set allowaccess ping https ssh http
next

end
```

**Command Explanation:**

| Command | Description |
|---|---|
| `config system interface` | Enters the network interface configuration mode. |
| `edit port2` | Selects the Port2 interface. |
| `edit port3` | Selects the Port3 interface. |
| `set ip` | Assigns an IP address and subnet mask. |
| `set allowaccess` | Enables the specified management access protocols. |
| `next` | Saves the current interface configuration and moves to the next one. |
| `end` | Exits the configuration mode. |

**Objective:**

- Configure the firewall network interfaces.
- Connect the user and server networks.
- Enable the required management access methods.

### 1.2 RADIUS Server Configuration

The following commands add the Windows Server NPS service as a RADIUS authentication server on FortiGate.

```bash
config user radius

edit "NPS_Server"
set server 192.xxx.xxx.xxx
set secret ********
next

end
```

**Command Explanation:**

| Command | Description |
|---|---|
| `config user radius` | Enters the RADIUS server configuration mode. |
| `edit "NPS_Server"` | Creates or selects the RADIUS server entry. |
| `set server` | Specifies the IP address of the NPS server. |
| `set secret` | Defines the shared secret used for RADIUS communication. |
| `next` | Saves the RADIUS server configuration. |
| `end` | Exits the configuration mode. |

**Objective:**

Establish communication between FortiGate and the NPS server to support centralized user authentication.

**Security Note:** The original RADIUS shared secret is not included in this document.

---

## 2. Kali Linux Network Testing

Kali Linux was used to perform basic network connectivity checks and security testing.

### 2.1 Connectivity Test

```bash
ping 192.xxx.xxx.xxx
```

**Description:**

The `ping` command checks whether the destination device is reachable over the network.

**Objective:**

- Verify connectivity between network devices.
- Check communication with the Windows Server.
- Identify basic network connectivity problems.

### 2.2 Network Discovery

```bash
nmap -sn 192.xxx.xxx.0/24
```

**Description:**

The `nmap -sn` command performs host discovery to identify active devices on a network without performing a port scan.

**Objective:**

- Discover active devices.
- Verify network visibility.
- Identify reachable hosts in the laboratory.

### 2.3 Port Scanning

```bash
nmap -sV 192.xxx.xxx.xxx
```

**Description:**

The `-sV` option attempts to identify the services and their versions running on accessible ports.

**Objective:**

- Identify exposed network services.
- Analyze the target system's accessible ports.
- Evaluate the effectiveness of firewall filtering rules.

### 2.4 Operating System Detection

```bash
nmap -O 192.xxx.xxx.xxx
```

**Description:**

The `-O` option attempts to identify the operating system of the target device using network responses.

**Objective:**

- Identify the operating system.
- Collect information about the target device.
- Support network security assessment.

---

## 3. Security and Configuration Notes

- All commands should only be executed in an authorized laboratory environment.
- IP addresses are anonymized using `192.xxx.xxx.xxx` placeholders.
- The original RADIUS shared secret must remain confidential.
- Firewall management access should be restricted to trusted administrators.
- Network scanning should only target systems for which permission has been granted.

---

## 4. Project Summary

The commands documented above support the main objectives of the project:

1. Configuring FortiGate network interfaces.
2. Establishing centralized authentication through NPS and RADIUS.
3. Verifying network connectivity.
4. Discovering active devices.
5. Identifying accessible services and operating systems.
6. Evaluating network segmentation and firewall security policies.

These operations demonstrate the practical use of firewall administration and basic network security testing in a virtualized infrastructure.
