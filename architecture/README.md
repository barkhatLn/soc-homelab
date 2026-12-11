# Lab Architecture

![VirtualBox](https://img.shields.io/badge/VirtualBox-Architecture-183A61)
![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04_LTS-E95420)

> SOC Home Lab · Blue Team · Deployment & Validation

## 01 — Infrastructure Overview

The SOC home lab consists of two virtual machines and two physical endpoints.

| System | Role |
|---|---|
| iMac 2020, 40 GB RAM | Virtualization host and monitored endpoint |
| Ubuntu Server 24.04.3 LTS | Central security monitoring and web application server |
| Kali Linux | Security testing machine |
| Windows laptop, 8 GB RAM | Monitored endpoint |

## 02 — Architecture Diagram

```mermaid
graph TD
    subgraph MAC["iMac - macOS"]
        MA[Wazuh Agent]
        subgraph VB["Oracle VirtualBox"]
            subgraph UB["Ubuntu Server"]
                WM[Wazuh Manager]
                FB[Filebeat]
                WI[Wazuh Indexer]
                WD[Wazuh Dashboard]
                WAF[SafeLine WAF]
                DV[DVWA]
                WM --> FB
                FB --> WI
                WI --> WD
                WAF --> DV
            end
            KL[Kali Linux]
        end
    end
    WIN[Windows Laptop - Wazuh Agent]
    MA --> WM
    WIN --> WM
    KL -.-> WAF
    classDef attack fill:#FDE8E7,stroke:#CF222E,color:#842029
    classDef secure fill:#DAFBE1,stroke:#238636,color:#116329
    classDef app fill:#FFF1D6,stroke:#BF8700,color:#633C01
    classDef management fill:#DDF4FF,stroke:#0969DA,color:#0550AE
    class KL attack
    class WAF secure
    class DV app
    class MAC,MA,VB,UB,WM,FB,WI,WD,WIN management
```


## 03 — Component Roles

- **Wazuh Manager:** security event analysis and alert generation.
- **Wazuh Indexer:** security event storage and indexing.
- **Wazuh Dashboard:** visualization and investigation.
- **Filebeat:** forwarding alerts to the indexer.
- **Wazuh Agents:** endpoint telemetry collection.
- **SafeLine WAF:** web application protection.
- **DVWA:** intentionally vulnerable web application.
- **Kali Linux:** controlled security testing.

## 04 — Network Configuration

- Hypervisor: Oracle VirtualBox
- Current network mode: internal lab network plus bridged Ubuntu management interface
- Network isolation: targeted restrictions implemented and selected TCP tests verified

## 05 — Current Limitations

- Full infrastructure isolation remains unverified; services share one Ubuntu VM.
- Sysmon is not yet installed.
- End-to-end security telemetry requires validation.
- WAF event integration with Wazuh requires validation.

## 06 — Planned Improvements

- [x] Implement isolated lab networking (selected TCP tests verified)
- [ ] Install Sysmon on Windows
- [ ] Validate endpoint telemetry
- [ ] Integrate WAF logs with Wazuh
- [ ] Validate security detection capabilities

---

**Skills demonstrated:** Virtualization · Security architecture · Telemetry design

**Project:** SOC Home Lab · **Category:** Blue Team
