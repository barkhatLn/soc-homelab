# Lab Architecture

## 1. Infrastructure Overview

The SOC home lab consists of two virtual machines
and two physical endpoints.

| System | Role |
|---|---|
| iMac 2020, 40 GB RAM | Virtualization host and monitored endpoint |
| Ubuntu Server 25.04 | Central security monitoring and web application server |
| Kali Linux | Security testing machine |
| Windows laptop, 8 GB RAM | Monitored endpoint |

## 2. Architecture Diagram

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
```


## 3. Component Roles

- **Wazuh Manager:** security event analysis and alert generation.
- **Wazuh Indexer:** security event storage and indexing.
- **Wazuh Dashboard:** visualization and investigation.
- **Filebeat:** forwarding alerts to the indexer.
- **Wazuh Agents:** endpoint telemetry collection.
- **SafeLine WAF:** web application protection.
- **DVWA:** intentionally vulnerable web application.
- **Kali Linux:** controlled security testing.

## 4. Network Configuration

- Hypervisor: Oracle VirtualBox
- Current network mode: Bridged Adapter
- Network isolation: planned

## 5. Current Limitations

- Lab network isolation is not yet implemented.
- Sysmon is not yet installed.
- End-to-end security telemetry requires validation.
- WAF event integration with Wazuh requires validation.

## 6. Planned Improvements

- [ ] Implement isolated lab networking
- [ ] Install Sysmon on Windows
- [ ] Validate endpoint telemetry
- [ ] Integrate WAF logs with Wazuh
- [ ] Validate security detection capabilities

