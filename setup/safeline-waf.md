# SafeLine WAF Deployment

![SafeLine](https://img.shields.io/badge/SafeLine-9.4.7-238636)
![Docker](https://img.shields.io/badge/Docker-29.10.1-2496ED)

> SOC Home Lab · Blue Team · Deployment & Validation

## 01 — Overview

SafeLine Web Application Firewall (WAF) is deployed on the Ubuntu Server VM to provide a protection layer for DVWA.

The deployment is containerized using Docker and Docker Compose.

The purpose of this component is to evaluate web application protection, attack detection, request filtering and security event logging.

## 02 — Deployment Configuration

| Parameter | Value |
|---|---|
| Product | SafeLine WAF |
| Edition | Community Edition |
| Container Image Version | 9.4.7 |
| Host OS | Ubuntu Server 24.04.3 LTS |
| Docker Version | 29.10.1 |
| Deployment Method | Docker Compose |
| Installation Path | /data/safeline |
| Management Port | 9443 |
| Docker Compose Version | 5.8.1 |

## 03 — Container Infrastructure

| Container | Image Version | Status |
|---|---|---|
| safeline-luigi | 9.4.7 | 🟢 Running |
| safeline-chaos | 9.4.7 | 🟢 Running |
| safeline-mgt | 9.4.7 | 🟢 Running / Healthy |
| safeline-pg | 15.18 | 🟢 Running / Healthy |
| safeline-detector | 9.4.7 | 🟢 Running / Healthy |
| safeline-fvm | 9.4.7 | 🟢 Running |
| safeline-tengine | 9.4.7 | 🟢 Running |

All seven containers were running at the time of verification.

## 04 — Docker Networking

| Parameter | Value |
|---|---|
| Network Name | safeline-ce |
| Driver | Bridge |
| Scope | Local |
| Subnet | 192.168.0.0/24 |
| Gateway | 192.168.0.1 |

The deployment includes a dedicated Docker bridge network for container communication.

## 05 — Management Interface

The SafeLine management container publishes the following port:

| Host Port | Container Port |
|---|---|
| 9443 | 1443 |

The management interface is bound to all host IPv4 and IPv6 addresses.

Management port 9443 was filtered from Kali in the December 11 tests.

## 06 — Installation Directory

The following files and directories were identified:

- docker-compose.yaml
- .env
- logs/
- resources/

The installation directory is owned by root and has restricted permissions.

Sensitive configuration files are excluded from public documentation.

## 07 — Protected Application Configuration

| Parameter | Value |
|---|---|
| Application | DVWA |
| Domain | dvwa.test |
| HTTP Port | 8081 |
| HTTPS Port | 8443 |
| Access Method | Reverse Proxy |
| Upstream | http://192.168.100.112:8080 |
| Upstream Status | Available |
| Backend Web Server | Apache |

The upstream IP address has been anonymized for public documentation.

### Request Flow

```mermaid
graph TD
    A[Kali Linux] -->|HTTP 8081| B[SafeLine WAF]
    A -->|HTTPS 8443| B
    B -->|HTTP 8080| C[Apache]
    C --> D[DVWA]
    D --> E[MySQL]
    B --> F[WAF Security Events]
    F -.-> G[Wazuh SIEM]
    classDef attack fill:#FDE8E7,stroke:#CF222E,color:#842029
    classDef secure fill:#DAFBE1,stroke:#238636,color:#116329
    classDef app fill:#FFF1D6,stroke:#BF8700,color:#633C01
    classDef management fill:#DDF4FF,stroke:#0969DA,color:#0550AE
    class A attack
    class B,F secure
    class C,D,E app
    class G management
```

SafeLine is configured as a reverse proxy with HTTP and HTTPS listeners.

Incoming requests are forwarded to the Apache backend on TCP port 8080.

### TLS Configuration

HTTPS is configured on port 8443.

Communication between SafeLine and the Apache backend uses HTTP.

Certificate validation and TLS testing are pending.

### Logging

The management interface provides access to the following sections:

- Attack Events
- Access Logs
- Error Logs

Log collection and integration with Wazuh SIEM require further validation.

### Potential Security Finding

Apache listens on TCP port 8080 on all interfaces.

This configuration may allow clients to access DVWA directly without passing through SafeLine.

Backend port 8080 was filtered from Kali in the December 11 tests.

## 08 — Verification Commands

<details>
<summary>View commands</summary>

```bash
docker --version

sudo docker ps -a

sudo docker network ls

sudo docker network inspect safeline-ce

sudo ls -la /data/safeline
```

</details>

## 09 — Security Observations

- SafeLine uses a dedicated Docker network.
- The management interface is published
  on all host addresses.
- Apache listens on TCP port 8080.
- Direct backend access from Kali was restricted; other paths remain unverified.
- Sensitive environment variables and
  credentials must not be published.
- Targeted network restrictions are implemented.

## 10 — Validation Checklist

- [x] Docker installed
- [x] Docker Compose version verified
- [x] SafeLine deployed
- [x] Container image versions verified
- [x] Container status verified
- [x] Docker network inspected
- [x] Management port identified
- [x] Installation directory inspected
- [x] Protected application configuration documented
- [x] Reverse proxy configuration inspected
- [x] Upstream availability indicated
- [x] HTTPS listener identified
- [x] Reverse proxy routing validated (HTTP / selected Kali path)
- [ ] TLS certificate validated
- [ ] WAF protection mode verified
- [x] Direct backend access tested (HTTP / selected Kali path)
- [x] Direct backend access restricted (HTTP / selected Kali path)
- [ ] WAF attack detection tested
- [ ] WAF log integration with Wazuh validated

Last verified: 2026-12-10.

> [!NOTE]
> December 11 validation: HTTP via SafeLine returned `302 Found` with `Location: login.php`; direct TCP 8080 was filtered from Kali. See [network isolation](../architecture/network-isolation.md). HTTPS and malicious request detection are not yet validated.

---

**Skills demonstrated:** Container networking · Reverse proxy configuration · WAF validation

**Project:** SOC Home Lab · **Category:** Blue Team
