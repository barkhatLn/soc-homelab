# Network Topology

## 1. Network Overview

The laboratory currently uses VirtualBox
Bridged Networking. Both virtual machines
are connected to the same local network.

IPv4 addresses are assigned via DHCP.

## 2. IP Addressing

| System | Interface | IPv4 Address |
|---|---|---|
| Router | LAN | 192.168.100.1 |
| Ubuntu Server | enp0s3 | 192.168.100.112/24 |
| Kali Linux | eth0 | 192.168.100.115/24 |
| Docker Bridge | docker0 | 172.17.0.1/16 |
| SafeLine | safeline-ce | 192.168.0.1/24 |

Home LAN addresses have been anonymized
for public documentation.

## 3. Network Diagram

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

```



## 4. Docker Networking

SafeLine uses a dedicated Docker bridge
network named safeline-ce.

- Network: 192.168.0.0/24
- Bridge address: 192.168.0.1
- Interface status: UP

The default Docker bridge is also present
but was inactive during inspection.

## 5. Local Name Resolution

The /etc/hosts file on Kali Linux contains
a local hostname mapping for DVWA.

Hostname: dvwa.test

Verification command:

```bash
getent hosts dvwa.test
```

## 6. Network Verification

The following Linux commands were used
to inspect network interfaces and routing:

```bash
ip -br addr
ip route
```

The results confirmed:

- Active network interfaces
- IPv4 address assignments
- Shared local subnet
- Default gateway configuration
- Docker network interfaces on Ubuntu

## 7. Security Considerations

The current bridged configuration does
not isolate the laboratory from the
physical home network.

Potential risks include:

- Exposure of vulnerable services to LAN devices
- Unintended access to laboratory services
- Insufficient network segmentation

## 8. Network Isolation Roadmap

- [ ] Design isolated lab network
- [ ] Configure VirtualBox network adapters
- [ ] Restrict access to vulnerable services
- [ ] Verify Wazuh agent connectivity
- [ ] Verify WAF functionality
- [ ] Validate network isolation
- [ ] Update network documentation
