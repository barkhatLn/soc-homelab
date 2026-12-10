# Kali Linux Security Testing Environment

## 1. Overview

Kali Linux is deployed as a dedicated
virtual machine for controlled security
testing within the SOC home lab.

Its primary purpose is to generate security
events and evaluate the detection capabilities
of Wazuh SIEM and SafeLine WAF.

## 2. System Configuration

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

## 3. Network Configuration

| Parameter | Value |
|---|---|
| Network Adapter | Bridged |
| Interface | eth0 |
| IPv4 Address | 192.168.100.115/24 |
| Default Gateway | 192.168.100.1 |
| Address Assignment | DHCP |
| Target Hostname | dvwa.test |

IP addresses have been anonymized
for public documentation.

## 4. Security Testing Tools

| Tool | Version | Purpose |
|---|---|---|
| Nmap | 7.991 | Network discovery and service enumeration |
| SQLMap | 1.10.11 stable | SQL injection testing |

Tool availability and versions were verified
using the command-line interface.

## 5. Planned Testing Workflow

```mermaid
graph TD
    A[Kali Linux] --> B[Controlled Security Testing]
    B --> C[SafeLine WAF]
    C --> D[DVWA]
    C -.-> E[Planned WAF Log Integration]
    E -.-> F[Wazuh SIEM]
    F --> G[Security Event Investigation]
```

The diagram represents the intended
testing and monitoring workflow.

## 6. Verification Commands

```bash
cat /etc/os-release
uname -r
free -h
nproc
df -h /
nmap --version
sqlmap --version
```

## 7. Troubleshooting

During system verification, the virtual
machine displayed a black screen while
remaining in the Running state.

Access was restored through a virtual
text console using Ctrl+Alt+F2.

Successful command execution confirmed
that the operating system remained
operational.

The root cause of the graphical issue
has not yet been confirmed.

## 8. Validation Checklist

- [x] Kali Linux deployed
- [x] Operating system version verified
- [x] System resources verified
- [x] Network configuration inspected
- [x] Nmap availability verified
- [x] SQLMap availability verified
- [x] Text console access verified
- [ ] Graphical interface issue resolved
- [ ] Network isolation implemented
- [ ] Controlled security testing performed
- [ ] Security events correlated with SIEM alerts

## 9. Security Boundaries

Security testing is restricted to authorized
laboratory systems.

Attack simulations will be performed after
appropriate network isolation is implemented.

Last verified: 2026-12-10.
