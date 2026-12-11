# Kali Linux Security Testing Environment

![Kali](https://img.shields.io/badge/Kali-2026.3-557C94)
![Nmap](https://img.shields.io/badge/Nmap-7.991-4682B4)

> SOC Home Lab · Blue Team · Deployment & Validation

## 01 — Overview

Kali Linux is deployed as a dedicated virtual machine for controlled security testing within the SOC home lab.

Its primary purpose is to generate security events and evaluate the detection capabilities of Wazuh SIEM and SafeLine WAF.

## 02 — System Configuration

| Parameter | Value |
|---|---|
| Operating System | Kali GNU/Linux Rolling |
| Release | 2026.3 |
| Kernel | 7.2.15+kali-amd64 |
| Architecture | x86_64 |
| Hypervisor | Oracle VirtualBox |
| CPU | 4 vCPU |
| RAM | 7.8 GiB |
| Swap | 4.1 GiB |
| Root Filesystem | 75 GB |
| Used Disk Space | 18 GB |
| Available Disk Space | 54 GB |

## 03 — Baseline Network Configuration

| Parameter | Value |
|---|---|
| Network Adapter | Bridged |
| Interface | eth0 |
| IPv4 Address | 192.168.100.115/24 |
| Default Gateway | 192.168.100.1 |
| Address Assignment | DHCP |
| Target Hostname | dvwa.test |

IP addresses have been anonymized for public documentation.

## 04 — Security Testing Tools

| Tool | Version | Purpose |
|---|---|---|
| Nmap | 7.991 | Network discovery and service enumeration |
| SQLMap | 1.10.11 stable | SQL injection testing |

Tool availability and versions were verified using the command-line interface.

## 05 — Planned Testing Workflow

```mermaid
graph TD
    A[Kali Linux] --> B[Controlled Security Testing]
    B --> C[SafeLine WAF]
    C --> D[DVWA]
    C -.-> E[Planned WAF Log Integration]
    E -.-> F[Wazuh SIEM]
    F --> G[Security Event Investigation]
    classDef attack fill:#FDE8E7,stroke:#CF222E,color:#842029
    classDef secure fill:#DAFBE1,stroke:#238636,color:#116329
    classDef app fill:#FFF1D6,stroke:#BF8700,color:#633C01
    classDef management fill:#DDF4FF,stroke:#0969DA,color:#0550AE
    class A,B attack
    class C,E secure
    class D app
    class F,G management
```

The diagram represents the intended testing and monitoring workflow.

## 06 — Verification Commands

<details>
<summary>View commands</summary>

```bash
cat /etc/os-release
uname -r
free -h
nproc
df -h /
nmap --version
sqlmap --version
```

</details>

## 07 — Troubleshooting

During system verification, the virtual machine displayed a black screen while remaining in the Running state.

Access was restored through a virtual text console using Ctrl+Alt+F2.

Successful command execution confirmed that the operating system remained operational.

The root cause of the graphical issue has not yet been confirmed.

## 08 — Validation Checklist

- [x] Kali Linux deployed
- [x] Operating system version verified
- [x] System resources verified
- [x] Network configuration inspected
- [x] Nmap availability verified
- [x] SQLMap availability verified
- [x] Text console access verified
- [x] Graphical interface available again (root cause unconfirmed)
- [x] Network isolation implemented (selected TCP tests verified)
- [ ] Controlled security testing performed
- [ ] Security events correlated with SIEM alerts

## 09 — Security Boundaries

Security testing is restricted to authorized laboratory systems.

Controlled attack simulations remain pending. Selected network restrictions have been verified.

Last verified: 2026-12-10.

## 10 — Current Network Update

Kali now uses the internal laboratory network. The Ubuntu lab target is `10.10.10.10`. The baseline address and gateway above are historical; current Kali address and hostname mapping require confirmation. See [network isolation](../architecture/network-isolation.md).

---

**Skills demonstrated:** Linux diagnostics · Tool verification · Network validation

**Project:** SOC Home Lab · **Category:** Blue Team
