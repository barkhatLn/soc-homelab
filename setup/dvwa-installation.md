# DVWA Deployment

![DVWA](https://img.shields.io/badge/DVWA-Lab_only-BF8700)
![Apache](https://img.shields.io/badge/Apache-2.4.58-D22128)
![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1)

> SOC Home Lab · Blue Team · Deployment & Validation

## 01 — Overview

Damn Vulnerable Web Application (DVWA) is deployed as an intentionally vulnerable web application within the SOC home lab.

Its purpose is to generate controlled web security events and evaluate WAF protection and SIEM detection capabilities.

## 02 — Technology Stack

| Component | Technology |
|---|---|
| Web Server | Apache 2.4.58 |
| PHP CLI | 8.3.6 |
| Database Engine | MySQL |
| MySQL Client Version | 8.0.46 |
| WAF | SafeLine |
| Application | DVWA |
| Operating System | Ubuntu Server 24.04.3 LTS |
| MySQL Service Status | 🟢 Active |

## 03 — Application Configuration

| Parameter | Value |
|---|---|
| Installation Path | /var/www/html/DVWA |
| Directory Owner | www-data |
| Directory Group | www-data |
| Apache Port | 8080 |
| Database Port | 3306 |
| Database Binding | 127.0.0.1 |
| Local Hostname | dvwa.test |
| Git Commit | 502ac15 |
| Commit Date | 2026-11-17 |

## 04 — Intended Application Data Flow

```mermaid
graph TD
    A[Kali Linux] --> B[SafeLine WAF]
    B --> C[Apache TCP 8080]
    C --> D[DVWA PHP Application]
    D --> E[MySQL TCP 3306]
    classDef attack fill:#FDE8E7,stroke:#CF222E,color:#842029
    classDef secure fill:#DAFBE1,stroke:#238636,color:#116329
    classDef app fill:#FFF1D6,stroke:#BF8700,color:#633C01
    classDef management fill:#DDF4FF,stroke:#0969DA,color:#0550AE
    class A attack
    class B secure
    class C,D,E app
```

The diagram represents the intended protected application workflow.

HTTP reverse proxy routing and selected backend restrictions were verified on December 11, 2026. HTTPS and attack detection remain pending.

## 05 — Service Verification

Commands:

<details>
<summary>View commands</summary>

```bash
apache2 -v
php -v
mysql --version
systemctl is-active apache2
sudo ss -tlnp
ls -la /var/www/html
```

</details>

Apache was confirmed active. MySQL listening sockets were observed on the loopback interface.

## 06 — Security Observations

### Database Network Binding

MySQL listens on the loopback interface, limiting direct remote database access.

### Potential WAF Bypass

Apache listens on TCP port 8080 on all interfaces.

Direct backend access from Kali was restricted in the December 11 tests. Other paths require validation.

### Network Segmentation

Targeted network segmentation was implemented on December 11. Full isolation remains unverified.

## 07 — Troubleshooting

### Git Repository Ownership

**Issue:**

Git returned a "detected dubious ownership" error when repository metadata was requested.

**Root Cause:**

The DVWA repository is owned by www-data, while the Git command was executed as root.

**Resolution:**

Executed the command as the repository owner:

<details>
<summary>View commands</summary>

```bash
sudo -u www-data git -C /var/www/html/DVWA log -1 --format="%h %ad %s" --date=short
```

</details>

**Result:**

- Repository metadata successfully retrieved.
- Git commit: 502ac15.
- Commit date: 2026-11-17.
- Repository ownership remained unchanged.
- No global Git security exceptions were added.

**Status:** Resolved.


## 08 — Validation Checklist

- [x] DVWA deployed
- [x] Apache version verified
- [x] PHP CLI version verified
- [x] MySQL client version verified
- [x] Application directory inspected
- [x] Listening ports inspected
- [x] Database network binding inspected
- [x] DVWA Git revision verified
- [x] WAF routing validated (HTTP / selected Kali path)
- [x] Direct backend access restricted (HTTP / selected Kali path)
- [ ] Apache log integration with Wazuh verified
- [ ] Controlled attack simulations performed

Last verified: 2026-12-10.

> [!NOTE]
> December 11 validation: HTTP via SafeLine returned `302 Found` with `Location: login.php`; direct TCP 8080 was filtered from Kali. See [network isolation](../architecture/network-isolation.md). HTTPS and malicious request detection are not yet validated.

---

**Skills demonstrated:** Web stack verification · Database binding · Git ownership troubleshooting

**Project:** SOC Home Lab · **Category:** Blue Team
