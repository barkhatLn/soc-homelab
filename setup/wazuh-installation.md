# Wazuh SIEM Deployment

![Wazuh](https://img.shields.io/badge/Wazuh-4.14.11_rc2-00A9E5)
![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04_LTS-E95420)

> SOC Home Lab · Blue Team · Deployment & Validation

## 01 — Deployment Overview

Wazuh was deployed as a single-node security monitoring platform on an Ubuntu Server virtual machine running in Oracle VirtualBox.

The deployment includes the Wazuh Manager, Indexer, Dashboard and Filebeat.

## 02 — System Configuration

| Parameter | Value |
|---|---|
| Operating System | Ubuntu Server 24.04.3 LTS |
| Hypervisor | Oracle VirtualBox |
| CPU | 4 vCPU |
| RAM | 7.4 GiB |
| Swap | Not configured |
| Wazuh Manager Version | 4.14.11 |
| Revision | rc2 |
| Deployment Type | Single-node |

## 03 — Installed Components

| Component | Purpose |
|---|---|
| Wazuh Manager | Event analysis and alert generation |
| Wazuh Indexer | Alert storage and indexing |
| Wazuh Dashboard | Security monitoring and investigation |
| Filebeat | Alert forwarding to the indexer |

## 04 — Deployment Verification

Verification performed on 2026-12-10.

### Version Verification

Command:

<details>
<summary>View commands</summary>

```bash
sudo /var/ossec/bin/wazuh-control info
```

</details>

Output:

<details>
<summary>View recorded output</summary>

```text
WAZUH_VERSION="v4.14.11"
WAZUH_REVISION="rc2"
WAZUH_TYPE="server"
```

</details>

### Service Status Verification

Command:

<details>
<summary>View commands</summary>

```bash
systemctl is-active wazuh-manager wazuh-indexer wazuh-dashboard filebeat
```

</details>

Results:

| Service | Status |
|---|---|
| wazuh-manager | 🟢 Active |
| wazuh-indexer | 🟢 Active |
| wazuh-dashboard | 🟢 Active |
| filebeat | 🟢 Active |

All four services were active at the time of verification.

### Agent Connectivity

Command:

<details>
<summary>View commands</summary>

```bash
sudo /var/ossec/bin/agent_control -l
```

</details>

Results:

| Agent ID | Endpoint | Status |
|---|---|---|
| 000 | Ubuntu Server | 🟢 Active/Local |
| 001 | macOS Endpoint | 🟢 Active |
| 002 | Windows Endpoint | 🟢 Active |

Endpoint names have been anonymized for public documentation.

## 05 — Resource Utilization

Commands:

<details>
<summary>View commands</summary>

```bash
free -h
nproc
```

</details>

| Metric | Observed Value |
|---|---|
| Total RAM | 7.4 GiB |
| Used RAM | 4.0 GiB |
| Available RAM | 3.4 GiB |
| CPU Count | 4 |
| Swap | 0 |

## 06 — Validation Checklist

- [x] Wazuh Manager deployed
- [x] Wazuh Indexer deployed
- [x] Wazuh Dashboard deployed
- [x] Filebeat deployed
- [x] Service status verified
- [x] macOS agent connected
- [x] Windows agent connected
- [ ] End-to-end log ingestion verified
- [ ] Alert generation validated
- [ ] Custom detection rules tested
- [ ] WAF log integration validated

## 07 — Current Limitations

The current deployment uses an rc2 revision. No swap space is configured.

Service availability and agent connectivity have been verified. Full detection capabilities and end-to-end telemetry still require testing.

## 08 — Operational Update · December 11

The manager encountered a startup timeout after reboot. Services were restored; the underlying delay was not conclusively diagnosed. See [troubleshooting and post-reboot validation](../architecture/network-isolation.md#06--troubleshooting-log). Physical agent connectivity requires revalidation after hardening.

---

**Skills demonstrated:** SIEM deployment · Service diagnostics · Agent verification

**Project:** SOC Home Lab · **Category:** Blue Team
