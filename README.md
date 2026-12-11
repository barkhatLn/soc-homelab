# SOC Home Lab

![Blue_Team](https://img.shields.io/badge/Blue_Team-Portfolio-0969DA)
![Wazuh](https://img.shields.io/badge/Wazuh-SIEM-00A9E5)
![Lab](https://img.shields.io/badge/Lab-In_progress-BF8700)

> SOC Home Lab · Blue Team · Deployment & Validation

## 01 — Project Overview

A personal cybersecurity home lab designed to develop practical skills in security monitoring, threat detection, log analysis, and incident investigation.

## 02 — Infrastructure

- Host: iMac 2020, macOS, 40 GB RAM
- Hypervisor: Oracle VirtualBox
- Networking: internal lab network and bridged management interface
- Server: Ubuntu Server 24.04.3 LTS
- Security Testing VM: Kali Linux
- Physical Endpoint: Windows laptop, 8 GB RAM

## 03 — Technology Stack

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

## 04 — Roadmap

- [x] Deploy Ubuntu Server
- [x] Deploy Wazuh SIEM
- [x] Configure macOS Wazuh Agent
- [x] Configure Windows Wazuh Agent
- [x] Deploy Kali Linux
- [x] Deploy DVWA
- [x] Deploy SafeLine WAF
- [x] Configure isolated lab networking (selected TCP tests verified)
- [ ] Install and configure Sysmon
- [ ] Validate security telemetry
- [ ] Perform controlled attack simulations
- [ ] Investigate security incidents
- [ ] Develop custom detection rules
- [ ] Document investigation results

## 05 — Documentation

| Area | Document |
| --- | --- |
| Architecture | [Readme](architecture/README.md) |
| Architecture | [Network Topology](architecture/network-topology.md) |
| Setup | [Wazuh Installation](setup/wazuh-installation.md) |
| Setup | [Macos Agent](setup/macos-agent.md) |
| Setup | [Kali Linux](setup/kali-linux.md) |
| Setup | [Dvwa Installation](setup/dvwa-installation.md) |
| Setup | [Safeline Waf](setup/safeline-waf.md) |
| Architecture | [Network isolation and hardening](architecture/network-isolation.md) |

> [!IMPORTANT]
> Selected network restrictions have been validated; full isolation and end-to-end detection remain unverified.

---

**Skills demonstrated:** Security monitoring · Lab architecture · Network hardening

**Project:** SOC Home Lab · **Category:** Blue Team
