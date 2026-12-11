# Network Topology

![Network](https://img.shields.io/badge/Network-Segmentation-0969DA)
![Netfilter](https://img.shields.io/badge/Netfilter-Firewall-238636)

> SOC Home Lab · Blue Team · Deployment & Validation

## 01 — Network Overview

The initial laboratory used VirtualBox Bridged Networking. Both virtual machines were connected to the same local network.

IPv4 addresses were assigned via DHCP in the initial configuration.

## 02 — Baseline IP Addressing

| System | Interface | IPv4 Address |
|---|---|---|
| Router | LAN | 192.168.100.1 |
| Ubuntu Server | enp0s3 | 192.168.100.112/24 |
| Kali Linux | eth0 | 192.168.100.115/24 |
| Docker Bridge | docker0 | 172.17.0.1/16 |
| SafeLine | safeline-ce | 192.168.0.1/24 |

Home LAN addresses have been anonymized for public documentation.

## 03 — Baseline Network Diagram

```mermaid

flowchart TD

    R["Router - Default Gateway"]

    LAN["Home LAN - 192.168.100.0/24"]

    R --- LAN

    LAN --- UB["Ubuntu Server - enp0s3"]

    LAN --- KL["Kali Linux - eth0"]

    subgraph SERVER["Ubuntu Server"]

        UB

        WM["Wazuh Stack"]

        DV["DVWA"]

        SL["SafeLine WAF"]

        SN["SafeLine Docker Network"]

        DN["Default Docker Bridge - DOWN"]

        UB --- WM

        UB --- DV

        UB --- SL

        SL --- SN

        UB --- DN

    end
    classDef attack fill:#FDE8E7,stroke:#CF222E,color:#842029
    classDef secure fill:#DAFBE1,stroke:#238636,color:#116329
    classDef app fill:#FFF1D6,stroke:#BF8700,color:#633C01
    classDef management fill:#DDF4FF,stroke:#0969DA,color:#0550AE
    class KL attack
    class SL,SN secure
    class DV app
    class R,LAN,UB,SERVER,WM,DN management
```



## 04 — Docker Networking

SafeLine uses a dedicated Docker bridge network named safeline-ce.

- Network: 192.168.0.0/24
- Bridge address: 192.168.0.1
- Interface status: UP

The default Docker bridge is also present but was inactive during inspection.

## 05 — Local Name Resolution

The /etc/hosts file on Kali Linux contains a local hostname mapping for DVWA.

Hostname: dvwa.test

Verification command:

<details>
<summary>View commands</summary>

```bash
getent hosts dvwa.test
```

</details>

## 06 — Network Verification

The following Linux commands were used to inspect network interfaces and routing:

<details>
<summary>View commands</summary>

```bash
ip -br addr
ip route
```

</details>

The results confirmed:

- Active network interfaces
- IPv4 address assignments
- Shared local subnet
- Default gateway configuration
- Docker network interfaces on Ubuntu

## 07 — Security Considerations

The initial bridged configuration did not isolate the laboratory from the physical home network.

Potential risks include:

- Exposure of vulnerable services to LAN devices
- Unintended access to laboratory services
- Insufficient network segmentation

## 08 — Network Isolation Roadmap

- [x] Design isolated lab network
- [x] Configure VirtualBox network adapters
- [x] Restrict access to vulnerable services
- [ ] Verify Wazuh agent connectivity
- [x] Verify WAF functionality (HTTP only)
- [ ] Validate network isolation
- [x] Update network documentation

## 09 — Current Network · December 11, 2026

| Interface | Zone | Address / role |
| --- | --- | --- |
| `enp0s3` | Management | Physical LAN |
| `enp0s8` | Laboratory | `10.10.10.10` |
| `eth0` (Kali) | Laboratory | Internal network |

```mermaid
flowchart TD
    K[Kali] --> N[Internal lab network]
    N --> F[Ubuntu firewall]
    F --> W[SafeLine 8081 / 8443]
    W --> A[DVWA 8080]
    F -. Blocked .-> A
    F -. Blocked .-> S[Wazuh management]
    M[Physical LAN] --> S
    classDef attack fill:#FDE8E7,stroke:#CF222E,color:#842029
    classDef secure fill:#DAFBE1,stroke:#238636,color:#116329
    classDef management fill:#DDF4FF,stroke:#0969DA,color:#0550AE
    class K attack
    class F,W secure
    class M,S management
```

> [!NOTE]
> The earlier IP table and diagram are retained as a historical baseline. Current Kali IP and hostname mapping require confirmation. See [hardening results](network-isolation.md).

---

**Skills demonstrated:** IP addressing · Docker networking · Network segmentation

**Project:** SOC Home Lab · **Category:** Blue Team
