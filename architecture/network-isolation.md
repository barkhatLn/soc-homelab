# Network Isolation & Security Hardening

![Platform](https://img.shields.io/badge/Ubuntu-24.04_LTS-E95420)
![Firewall](https://img.shields.io/badge/Firewall-Netfilter-0969DA)
![Validation](https://img.shields.io/badge/Selected_TCP_tests-Passed-238636)

> SOC Home Lab · Blue Team · December 11, 2026

## 01 — Executive summary

Network segmentation and interface-specific firewall rules restrict access from Kali Linux while preserving the intended application path through SafeLine WAF.

| Metric | Result |
| --- | ---: |
| Open IPv4 ports in tested set | **9 → 2** |
| Reduction in tested open ports | **77.8%** |
| Open IPv6 ports in tested set | **0 / 12** |
| Services active after recovery | **7 / 7** |
| Firewall persistence | Verified |
| WAF HTTP connectivity | Verified |

![Before](https://img.shields.io/badge/Before-9_open_ports-DA3633?style=for-the-badge)
![After](https://img.shields.io/badge/After-2_open_ports-238636?style=for-the-badge)

> [!NOTE]
> The baseline scan was performed after backend port 8080 had already been restricted. Results cover twelve selected TCP ports, not the entire attack surface.

## 02 — Security objectives

- [x] Separate laboratory and management networks.
- [x] Restrict direct backend access.
- [x] Protect administrative services from Kali.
- [x] Implement IPv4 and IPv6 filtering.
- [x] Restrict Docker-published management access.
- [x] Preserve WAF HTTP connectivity.
- [x] Verify firewall persistence after reboot.

## 03 — Network architecture

```mermaid
flowchart TD
    K["Kali Linux"] --> N["Internal lab network"]
    N --> F["Netfilter firewall"]
    subgraph U["Ubuntu Server"]
        F --> W["SafeLine WAF: 8081 / 8443"]
        W --> A["Apache / DVWA: 8080"]
        A --> D["MySQL"]
        F -. Blocked .-> A
        F -. Blocked .-> S["Wazuh SIEM"]
        F -. Blocked .-> G["SafeLine management: 9443"]
    end
    M["Physical management network"] --> S
    M --> G
    E["macOS / Windows endpoints"] --> S
    classDef attack fill:#FDE8E7,stroke:#CF222E,color:#842029
    classDef secure fill:#DAFBE1,stroke:#238636,color:#116329
    classDef app fill:#FFF1D6,stroke:#BF8700,color:#633C01
    classDef management fill:#DDF4FF,stroke:#0969DA,color:#0550AE
    class K attack
    class F,W secure
    class A,D app
    class M,S,G,E management
```

*Logical architecture; management paths represent intended access.*

| Interface | Zone | Purpose |
| --- | --- | --- |
| `enp0s3` | Management | Physical network |
| `enp0s8` | Laboratory | Internal network |
| `eth0` | Laboratory | Kali connectivity |

**Ubuntu laboratory IP:** `10.10.10.10`

## 04 — Security controls

### Control 01 · Backend protection

**Risk:** Direct Apache access could bypass the WAF.

**Implementation:** Drop incoming TCP traffic to port 8080 on both external interfaces.

<details>
<summary>Firewall configuration</summary>

```bash
sudo iptables -I INPUT -i enp0s3 -p tcp --dport 8080 -j DROP
sudo iptables -I INPUT -i enp0s8 -p tcp --dport 8080 -j DROP
sudo ip6tables -I INPUT -i enp0s3 -p tcp --dport 8080 -j DROP
sudo ip6tables -I INPUT -i enp0s8 -p tcp --dport 8080 -j DROP
```

</details>

**Validation:** Port 8080 was filtered from Kali.

### Control 02 · Management plane protection

**Risk:** Administrative services exposed to the laboratory network.

**Implementation:** Interface-specific filtering of selected administrative TCP ports.

<details>
<summary>IPv4 and IPv6 rules</summary>

```bash
sudo iptables -I INPUT -i enp0s8 -p tcp \
  -m multiport --dports 22,443,1514,1515,9200,9300,9443,55000,65443 -j DROP
sudo ip6tables -I INPUT -i enp0s8 -p tcp \
  -m multiport --dports 22,443,1514,1515,9200,9300,9443,55000,65443 -j DROP
```

</details>

**Validation:** All selected administrative ports were filtered in final scans.

### Control 03 · Docker traffic filtering

**Risk:** Docker-published ports may traverse forwarding chains rather than INPUT.

**Implementation:** Restrict SafeLine management in DOCKER-USER using the original destination port.

<details>
<summary>Docker firewall rules</summary>

```bash
sudo iptables -I DOCKER-USER -i enp0s8 -p tcp \
  -m conntrack --ctorigdstport 9443 -j DROP
sudo ip6tables -I DOCKER-USER -i enp0s8 -p tcp \
  -m conntrack --ctorigdstport 9443 -j DROP
```

</details>

**Validation:** Port 9443 changed from open to filtered in IPv4 testing.

### Control 04 · Forwarding restrictions

**Risk:** Forwarded traffic between laboratory and physical networks.

<details>
<summary>Forwarding rules</summary>

```bash
sudo iptables -I DOCKER-USER -i enp0s8 -o enp0s3 -j DROP
sudo iptables -I DOCKER-USER -i enp0s3 -o enp0s8 -j DROP
sudo ip6tables -I DOCKER-USER -i enp0s8 -o enp0s3 -j DROP
sudo ip6tables -I DOCKER-USER -i enp0s3 -o enp0s8 -j DROP
```

</details>

**Validation:** Rules present; end-to-end forwarding isolation remains to be tested.

### Control 05 · Firewall persistence

**Implementation:** Install `iptables-persistent` and retain firewall configuration.

<details>
<summary>Verification commands</summary>

```bash
sudo iptables -S INPUT
sudo iptables -S DOCKER-USER
sudo ip6tables -S INPUT
sudo ip6tables -S DOCKER-USER
```

</details>

**Validation:** Rules remained present after reboot; scans reproduced expected results.

## 05 — Security validation

### Test 01 · IPv4 attack surface assessment

**Target:** `10.10.10.10` · **Method:** TCP connect scan from Kali.

```bash
nmap -n -Pn -sT \
  -p 22,443,1514,1515,8080,8081,8443,9200,9300,9443,55000,65443 \
  10.10.10.10
```

| Port | Service | Before | After |
| ---: | --- | --- | --- |
| 22 | SSH | 🔴 Open | 🟢 Filtered |
| 443 | Wazuh Dashboard | 🔴 Open | 🟢 Filtered |
| 1514 | Agent communication | 🔴 Open | 🟢 Filtered |
| 1515 | Agent enrollment | 🔴 Open | 🟢 Filtered |
| 8080 | Apache / DVWA | Filtered | 🟢 Filtered |
| 8081 | WAF HTTP | Open | 🔵 Open |
| 8443 | WAF HTTPS | Open | 🔵 Open |
| 9200 | Wazuh Indexer | Closed | 🟢 Filtered |
| 9300 | Indexer transport | Closed | 🟢 Filtered |
| 9443 | WAF management | 🔴 Open | 🟢 Filtered |
| 55000 | Wazuh API | 🔴 Open | 🟢 Filtered |
| 65443 | Additional service | 🔴 Open | 🟢 Filtered |

> [!TIP]
> Only the two intended WAF ports remained open among the twelve tested IPv4 TCP ports.

### Test 02 · IPv6 assessment

```bash
nmap -6 -n -Pn -sT \
  -p 22,443,1514,1515,8080,8081,8443,9200,9300,9443,55000,65443 \
  fe80::a00:27ff:fead:4bd8%eth0
```

| State | Count |
| --- | ---: |
| Open | 0 |
| Filtered | 10 |
| Closed | 2 |

WAF application ports were closed over the tested IPv6 path; the other selected ports were filtered.

### Test 03 · Direct backend access

```bash
curl -I --max-time 5 http://10.10.10.10:8080/DVWA/
```

**Result:** Direct access was restricted, consistent with the filtered Nmap state.

### Test 04 · WAF HTTP availability

```bash
curl -I --max-time 10 -H "Host: dvwa.test" \
  http://10.10.10.10:8081/DVWA/
```

```http
HTTP/1.1 302 Found
Location: login.php
```

> [!IMPORTANT]
> This confirms HTTP reverse proxy connectivity, not malicious request detection or HTTPS certificate security.

## 06 — Troubleshooting log

| Issue | Finding | Resolution / outcome |
| --- | --- | --- |
| SafeLine upstream restriction | Loopback upstream rejected | Interface-specific filtering instead |
| Nmap resolver failure | Scan aborted | DNS resolution disabled with `-n`; scans completed |
| Wazuh startup timeout | Manager exceeded startup timeout | Services restored; underlying delay not conclusively diagnosed |

<details>
<summary>Wazuh diagnostic commands</summary>

```bash
sudo journalctl -u wazuh-manager -b -n 40 --no-pager
sudo systemctl show wazuh-manager wazuh-indexer -p Id -p TimeoutStartUSec
```

| Service | Initial timeout |
| --- | --- |
| Wazuh Manager | 45 seconds |
| Wazuh Indexer | 3 minutes |

</details>

## 07 — Post-reboot validation

| Component | Status |
| --- | --- |
| Wazuh Manager | 🟢 Active |
| Wazuh Indexer | 🟢 Active |
| Wazuh Dashboard | 🟢 Active |
| Filebeat | 🟢 Active |
| Apache | 🟢 Active |
| MySQL | 🟢 Active |
| Docker | 🟢 Active |

```bash
sudo systemctl is-active wazuh-manager wazuh-indexer \
  wazuh-dashboard filebeat apache2 mysql docker
```

- [x] IPv4 and IPv6 firewall rules retained.
- [x] Docker filtering rules retained.
- [x] IPv4 and IPv6 scan results reproduced.
- [x] WAF HTTP connectivity retained.
- [x] Seven checked services active after recovery.

## 08 — Evidence

Planned evidence directory: `evidence/network-isolation/`.

| ID | Evidence | Proposed filename |
| --- | --- | --- |
| E01 | Initial IPv4 scan | `01-ipv4-before-hardening.png` |
| E02 | Final IPv4 scan | `02-ipv4-after-hardening.png` |
| E03 | Backend restriction | `03-backend-access-blocked.png` |
| E04 | WAF HTTP response | `04-waf-access-validation.png` |
| E05 | IPv6 scan | `05-ipv6-validation.png` |
| E06 | Persistent firewall rules | `06-firewall-persistence.png` |
| E07 | Wazuh startup error | `07-wazuh-startup-timeout.png` |
| E08 | Post-reboot IPv4 scan | `08-post-reboot-ipv4.png` |
| E09 | Post-reboot IPv6 scan | `09-post-reboot-ipv6.png` |

> [!CAUTION]
> Redact session cookies, credentials, private keys and sensitive host information before publishing screenshots.

## 09 — Skills demonstrated

![Linux](https://img.shields.io/badge/Linux-Administration-FCC624?logo=linux&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-Networking-2496ED?logo=docker&logoColor=white)
![Nmap](https://img.shields.io/badge/Nmap-Validation-4682B4)
![Wazuh](https://img.shields.io/badge/Wazuh-SIEM-00A9E5)

| Principle | Practical application |
| --- | --- |
| Defense in depth | WAF and host firewall |
| Network segmentation | Separate lab and management interfaces |
| Least exposure | Restrict selected services |
| Management plane protection | Administrative port filtering |
| Control validation | IPv4 and IPv6 scans |
| Operational resilience | Persistent rules and reboot testing |
| Troubleshooting | Journal analysis and service recovery |

## 10 — Limitations and future improvements

> [!IMPORTANT]
> This configuration reduces exposure but does not constitute complete infrastructure isolation. Wazuh, SafeLine and DVWA share one server, and the firewall uses targeted restrictions rather than default-deny filtering.

- [ ] Verify all physical endpoint agents.
- [ ] Validate HTTPS application access and certificates.
- [ ] Assess remaining TCP and UDP ports.
- [ ] Validate forwarding isolation end to end.
- [ ] Document post-hardening snapshots.
- [ ] Integrate WAF security events into Wazuh.
- [ ] Evaluate separate VMs for vulnerable workloads and SIEM.

## 11 — Conclusion

The selected IPv4 TCP port exposure decreased from nine open ports to two. Administrative and direct backend access were restricted from Kali while the intended HTTP application path remained operational. Post-reboot checks confirmed persistence of the tested restrictions.

---

**Project:** SOC Home Lab · **Category:** Blue Team / Network Hardening
