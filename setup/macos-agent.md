# macOS Endpoint Monitoring

![macOS](https://img.shields.io/badge/macOS-26.7.3-555555)
![Wazuh](https://img.shields.io/badge/Wazuh-Agent_001-00A9E5)

> SOC Home Lab · Blue Team · Deployment & Validation

## 01 — Overview

A Wazuh Agent was deployed on the physical macOS host to enable centralized endpoint monitoring and security event collection.

The agent communicates with the Wazuh Manager running on the Ubuntu Server VM.

## 02 — Endpoint Configuration

| Parameter | Value |
|---|---|
| Hardware | iMac 2020 |
| Operating System | macOS 26.7.3 |
| OS Build | 25G342 |
| Agent ID | 001 |
| Agent Version | 4.14.11 |
| Revision | rc2 |
| Agent Type | Agent |

## 03 — Manager Connection

Configuration file:

`/Library/Ossec/etc/ossec.conf`

| Parameter | Value |
|---|---|
| Manager Address | 192.168.100.112 |
| Port | 1514 |
| Protocol | TCP |
| Encryption | AES |
| Notification Interval | 10 seconds |
| Reconnection Interval | 60 seconds |
| Automatic Restart | Enabled |
| Agent Buffer | Enabled |

The manager IP address has been anonymized for public documentation.

## 04 — Agent Configuration

Sanitized client configuration:

<details>
<summary>View sanitized configuration</summary>

```xml
<client>
  <server>
    <address>192.168.100.112</address>
    <port>1514</port>
    <protocol>tcp</protocol>
  </server>
  <notify_time>10</notify_time>
  <time-reconnect>60</time-reconnect>
  <auto_restart>yes</auto_restart>
  <crypto_method>aes</crypto_method>
</client>
```

</details>

## 05 — Configured Log Sources

| Source | Monitoring Purpose |
|---|---|
| sudo | Privileged command execution |
| sshd | SSH-related activity |
| sessionlogoutd | Session termination |
| tccd | Selected privacy and access control events |
| screensharingd | Authentication activity |
| securityd | Selected security session events |
| netstat | Listening network ports |

Listening TCP and UDP ports are collected every 360 seconds.

macOS system events are collected using configured Unified Logging queries.

## 06 — Agent Process Verification

Command:

<details>
<summary>View commands</summary>

```bash
sudo /Library/Ossec/bin/wazuh-control status
```

</details>

Results:

| Process | Status |
|---|---|
| wazuh-modulesd | 🟢 Running |
| wazuh-logcollector | 🟢 Running |
| wazuh-syscheckd | 🟢 Running |
| wazuh-agentd | 🟢 Running |
| wazuh-execd | 🟢 Running |

## 07 — Data Flow

```mermaid
graph TD
    A[macOS Unified Logs] --> C[Wazuh Agent]
    B[Network Port Monitoring] --> C
    C -->|TCP 1514| D[Wazuh Manager]
    D --> E[Filebeat]
    E --> F[Wazuh Indexer]
    F --> G[Wazuh Dashboard]
    classDef attack fill:#FDE8E7,stroke:#CF222E,color:#842029
    classDef secure fill:#DAFBE1,stroke:#238636,color:#116329
    classDef app fill:#FFF1D6,stroke:#BF8700,color:#633C01
    classDef management fill:#DDF4FF,stroke:#0969DA,color:#0550AE
    class A,C,B,D,E,F,G management
```

## 08 — Verification Commands

<details>
<summary>View commands</summary>

```bash
sw_vers

sudo /Library/Ossec/bin/wazuh-control info

sudo /Library/Ossec/bin/wazuh-control status

sudo grep -A 15 '<client>' /Library/Ossec/etc/ossec.conf

sudo grep -A 6 '<localfile>' /Library/Ossec/etc/ossec.conf
```

</details>

## 09 — Validation Checklist

- [x] Wazuh Agent installed
- [x] Agent version verified
- [x] Manager connection configured
- [x] Agent processes verified
- [x] Agent connectivity confirmed
- [x] Log collection configuration inspected
- [ ] Authentication event ingestion tested
- [ ] Privilege escalation detection tested
- [ ] File integrity monitoring validated
- [ ] Alert generation verified

## 10 — Current Status

Agent connectivity, process availability and local log collection configuration were verified on 2026-12-10.

End-to-end event ingestion and detection capabilities require further validation.

---

**Skills demonstrated:** Endpoint monitoring · XML configuration · Unified Logging

**Project:** SOC Home Lab · **Category:** Blue Team
