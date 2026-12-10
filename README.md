
# SOC Home Lab

## Project Overview

A personal cybersecurity home lab designed
to develop practical skills in security
monitoring, threat detection, log analysis,
and incident investigation.

## Infrastructure

- Host: iMac 2020, macOS, 40 GB RAM
- Hypervisor: Oracle VirtualBox
- Networking: Bridged Adapter
- Server: Ubuntu Server 25.04
- Security Testing VM: Kali Linux
- Physical Endpoint: Windows laptop, 8 GB RAM

## Technology Stack

| Component | Technology |
|---|---|
| SIEM / XDR | Wazuh |
| SIEM Backend | Wazuh Indexer |
| Visualization | Wazuh Dashboard |
| Log Shipping | Filebeat |
| WAF | SafeLine |
| Vulnerable Application | DVWA |
| Security Testing | Kali Linux |
| Endpoint Monitoring | Wazuh Agents |
| Monitored Endpoints | macOS, Windows |

## Roadmap

- [x] Deploy Ubuntu Server
- [x] Deploy Wazuh SIEM
- [x] Configure macOS Wazuh Agent
- [x] Configure Windows Wazuh Agent
- [x] Deploy Kali Linux
- [x] Deploy DVWA
- [x] Deploy SafeLine WAF
- [ ] Configure isolated lab networking
- [ ] Install and configure Sysmon
- [ ] Validate security telemetry
- [ ] Perform controlled attack simulations
- [ ] Investigate security incidents
- [ ] Develop custom detection rules
- [ ] Document investigation results
