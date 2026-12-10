# DVWA Deployment

## 1. Overview

Damn Vulnerable Web Application (DVWA)
is deployed as an intentionally vulnerable
web application within the SOC home lab.

Its purpose is to generate controlled
web security events and evaluate WAF
protection and SIEM detection capabilities.

## 2. Technology Stack

| Component | Technology |
|---|---|
| Web Server | Apache 2.4.58 |
| PHP CLI | 8.3.6 |
| Database Engine | MySQL |
| MySQL Client Version | 8.0.46 |
| WAF | SafeLine |
| Application | DVWA |
| Operating System | Ubuntu Server 24.04.3 LTS |
| MySQL Service Status | Active |

## 3. Application Configuration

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

## 4. Intended Application Data Flow

```mermaid
graph TD
    A[Kali Linux] --> B[SafeLine WAF]
    B --> C[Apache TCP 8080]
    C --> D[DVWA PHP Application]
    D --> E[MySQL TCP 3306]
```

The diagram represents the intended
protected application workflow.

WAF routing and backend access restrictions
require further validation.

## 5. Service Verification

Commands:

```bash
apache2 -v
php -v
mysql --version
systemctl is-active apache2
sudo ss -tlnp
ls -la /var/www/html
```

Apache was confirmed active.
MySQL listening sockets were observed
on the loopback interface.

## 6. Security Observations

### Database Network Binding

MySQL listens on the loopback interface,
limiting direct remote database access.

### Potential WAF Bypass

Apache listens on TCP port 8080
on all interfaces.

Direct backend accessibility must be
tested to determine whether requests
can bypass the WAF.

### Network Segmentation

The current bridged network configuration
requires additional isolation before
controlled attack simulations.

## 7. Troubleshooting

### Git Repository Ownership

**Issue:**

Git returned a "detected dubious ownership"
error when repository metadata was requested.

**Root Cause:**

The DVWA repository is owned by www-data,
while the Git command was executed as root.

**Resolution:**

Executed the command as the repository owner:

```bash
sudo -u www-data git -C /var/www/html/DVWA log -1 --format="%h %ad %s" --date=short
```

**Result:**

- Repository metadata successfully retrieved.
- Git commit: 502ac15.
- Commit date: 2026-11-17.
- Repository ownership remained unchanged.
- No global Git security exceptions were added.

**Status:** Resolved.


## 8. Validation Checklist

- [x] DVWA deployed
- [x] Apache version verified
- [x] PHP CLI version verified
- [x] MySQL client version verified
- [x] Application directory inspected
- [x] Listening ports inspected
- [x] Database network binding inspected
- [x] DVWA Git revision verified
- [ ] WAF routing validated
- [ ] Direct backend access restricted
- [ ] Apache log integration with Wazuh verified
- [ ] Controlled attack simulations performed

Last verified: 2026-12-10.
