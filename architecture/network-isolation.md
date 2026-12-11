Network Isolation & Security Hardening

Project focus: Network segmentation, attack surface reduction, management plane protection and security control validation in a SOC home lab.

⸻

01 — Executive Summary

This project implements network segmentation and firewall hardening to restrict access from the attack simulation environment while maintaining application availability through SafeLine WAF.

Metric	Result
Open IPv4 ports within the tested set	9 → 2
Reduction in tested open ports	77.8%
Open IPv6 ports within the tested set	0 / 12
Operational services after troubleshooting	7 / 7
Firewall persistence	Verified
WAF HTTP availability	Verified

[!NOTE]
The initial port scan was performed after direct backend access had already been restricted. The reduction applies to the twelve selected TCP ports, not the entire network attack surface.

⸻

02 — Security Objectives

* [x]	Separate attack simulation and management networks.
* [x]	Restrict direct access to the vulnerable application.
* [x]	Protect administrative services from the laboratory network.
* [x]	Implement IPv4 and IPv6 firewall restrictions.
* [x]	Restrict access to Docker-published management services.
* [x]	Preserve WAF HTTP application availability.
* [x]	Verify firewall persistence after reboot.

⸻

03 — Network Architecture

flowchart TD
    K["Kali Linux<br/>Attack Simulation"]
    N["Internal Lab Network"]
    M["Physical Management Network"]
    E["macOS / Windows<br/>Monitored Endpoints"]
    subgraph U["Ubuntu Server"]
        direction TB
        F["Netfilter Firewall"]
        W["SafeLine WAF<br/>8081 / 8443"]
        A["Apache / DVWA<br/>8080"]
        D["MySQL"]
        S["Wazuh SIEM<br/>Management Services"]
        G["SafeLine Management<br/>9443"]
        F --> W
        W --> A
        A --> D
    end
    K --> N
    N --> F
    F -. Blocked .-> A
    F -. Blocked .-> S
    F -. Blocked .-> G
    M --> S
    M --> G
    E --> S
    classDef attacker fill:#FDE8E7,stroke:#CF222E,color:#842029
    classDef network fill:#E8EEF7,stroke:#64748B,color:#334155
    classDef security fill:#DAFBE1,stroke:#238636,color:#116329
    classDef vulnerable fill:#FFF1D6,stroke:#BF8700,color:#633C01
    classDef monitoring fill:#DDF4FF,stroke:#0969DA,color:#0550AE
    class K attacker
    class N,M network
    class F,W security
    class A,D vulnerable
    class S,G,E monitoring

Logical architecture showing the intended separation of attack simulation, application and management traffic.

Network Interfaces

Interface	Security zone	Purpose
enp0s3	Management	Physical network connectivity
enp0s8	Laboratory	Internal attack simulation network
eth0	Laboratory	Kali Linux connectivity

Ubuntu laboratory IP: 10.10.10.10

Traffic Policy

Source	Destination	Policy
Kali	SafeLine HTTP — 8081	Allowed
Kali	SafeLine HTTPS — 8443	TCP allowed
Kali	Apache — 8080	Denied
Kali	Wazuh administrative services	Denied
Kali	SafeLine Management — 9443	Denied
Management network	Administrative services	Intended access
Laboratory network	Physical network forwarding	Configured deny

⸻

04 — Security Controls

Control 01 · Backend Protection

Risk: Direct access to Apache could allow requests to bypass the WAF.

Implementation: Block incoming TCP traffic on port 8080 through both external network interfaces.

<details>
<summary><b>View firewall configuration</b></summary>
<br>
sudo iptables -I INPUT -i enp0s3 -p tcp --dport 8080 -j DROP
sudo iptables -I INPUT -i enp0s8 -p tcp --dport 8080 -j DROP

Equivalent IPv6 rules:

sudo ip6tables -I INPUT -i enp0s3 -p tcp --dport 8080 -j DROP
sudo ip6tables -I INPUT -i enp0s8 -p tcp --dport 8080 -j DROP
</details>

Validation: Direct HTTP access from Kali resulted in a connection timeout.

⸻

Control 02 · Management Plane Protection

Risk: Exposure of administrative services to the attack simulation environment.

Implementation: Apply interface-specific filtering to administrative TCP ports.

<details>
<summary><b>View IPv4 and IPv6 rules</b></summary>
<br>
sudo iptables -I INPUT -i enp0s8 -p tcp \
-m multiport \
--dports 22,443,1514,1515,9200,9300,9443,55000,65443 \
-j DROP
sudo ip6tables -I INPUT -i enp0s8 -p tcp \
-m multiport \
--dports 22,443,1514,1515,9200,9300,9443,55000,65443 \
-j DROP
</details>

Validation: All selected administrative ports were reported as filtered.

⸻

Control 03 · Docker Traffic Filtering

Risk: Docker-published ports may be processed through forwarding chains rather than the standard INPUT chain.

Implementation: Use the DOCKER-USER chain to restrict access to SafeLine Management.

<details>
<summary><b>View Docker firewall rules</b></summary>
<br>
sudo iptables -I DOCKER-USER -i enp0s8 -p tcp \
-m conntrack --ctorigdstport 9443 -j DROP
sudo ip6tables -I DOCKER-USER -i enp0s8 -p tcp \
-m conntrack --ctorigdstport 9443 -j DROP

The conntrack module matches the original destination port before Docker destination NAT.

</details>

Validation: TCP port 9443 changed from open to filtered in the IPv4 laboratory scan.

⸻

Control 04 · Network Forwarding Restrictions

Risk: Forwarded traffic between the laboratory and physical networks.

Implementation: Block forwarding between the two network interfaces through the DOCKER-USER chain.

<details>
<summary><b>View forwarding restrictions</b></summary>
<br>
sudo iptables -I DOCKER-USER -i enp0s8 -o enp0s3 -j DROP
sudo iptables -I DOCKER-USER -i enp0s3 -o enp0s8 -j DROP
sudo ip6tables -I DOCKER-USER -i enp0s8 -o enp0s3 -j DROP
sudo ip6tables -I DOCKER-USER -i enp0s3 -o enp0s8 -j DROP
</details>

Validation: Rule presence was verified. End-to-end forwarding isolation requires additional testing.

⸻

Control 05 · Firewall Persistence

Risk: Loss of firewall restrictions after restarting the server.

Implementation: Install iptables-persistent and preserve the firewall configuration.

<details>
<summary><b>View verification commands</b></summary>
<br>
sudo iptables -S INPUT
sudo iptables -S DOCKER-USER
sudo ip6tables -S INPUT
sudo ip6tables -S DOCKER-USER
</details>

Validation: Firewall rules remained present after reboot. IPv4 and IPv6 scans reproduced the expected results.

⸻

05 — Security Validation

Test 01 · IPv4 Attack Surface Assessment

Target: 10.10.10.10

Method: TCP connect scan from Kali Linux.

<details>
<summary><b>View Nmap command</b></summary>
<br>
nmap -n -Pn -sT \
-p 22,443,1514,1515,8080,8081,8443,9200,9300,9443,55000,65443 \
10.10.10.10
</details>

Port	Service	Before	After
22	SSH	🔴 Open	🟢 Filtered
443	Wazuh Dashboard	🔴 Open	🟢 Filtered
1514	Agent communication	🔴 Open	🟢 Filtered
1515	Agent enrollment	🔴 Open	🟢 Filtered
8080	Apache / DVWA	Filtered	🟢 Filtered
8081	WAF HTTP	Open	🔵 Open
8443	WAF HTTPS	Open	🔵 Open
9200	Wazuh Indexer	Closed	🟢 Filtered
9300	Indexer transport	Closed	🟢 Filtered
9443	WAF Management	🔴 Open	🟢 Filtered
55000	Wazuh API	🔴 Open	🟢 Filtered
65443	Additional service	🔴 Open	🟢 Filtered

Legend: 🔴 Unwanted exposure · 🟢 Expected restriction · 🔵 Intended exposure

[!TIP]
Only the two intended WAF ports remained open among the twelve tested IPv4 TCP ports.

⸻

Test 02 · IPv6 Security Assessment

The same twelve TCP ports were tested using the Ubuntu laboratory interface’s IPv6 link-local address.

<details>
<summary><b>View IPv6 scan command</b></summary>
<br>
nmap -6 -n -Pn -sT \
-p 22,443,1514,1515,8080,8081,8443,9200,9300,9443,55000,65443 \
fe80::a00:27ff:fead:4bd8%eth0
</details>

Port state	Count
Open	0
Filtered	10
Closed	2

The WAF application ports were closed over the tested IPv6 path. Administrative ports and the Apache backend port were filtered.

⸻

Test 03 · Direct Backend Access

Objective: Verify that Kali cannot access DVWA directly through Apache.

curl -I --max-time 5 http://10.10.10.10:8080/DVWA/

Observed response:

curl: (28) Connection timed out

[!NOTE]
The connection timeout and Nmap filtered state are consistent with the configured DROP rules.

⸻

Test 04 · WAF Application Availability

Objective: Confirm that the intended application path remains operational.

curl -I --max-time 10 -H "Host: dvwa.test" \
http://10.10.10.10:8081/DVWA/

Observed response:

HTTP/1.1 302 Found
Location: login.php

The application successfully returned a redirect to the DVWA login page through SafeLine.

[!IMPORTANT]
This test confirms HTTP connectivity through the reverse proxy. It does not independently validate malicious request detection or HTTPS certificate security.

⸻

06 — Troubleshooting Log

Issue 01 · SafeLine Upstream Restriction

Stage	Description
Problem	SafeLine rejected the loopback upstream address.
Finding	127.0.0.1 was classified as a prohibited special-use address.
Resolution	Interface-specific firewall restrictions were implemented instead.
Verification	Direct backend access failed while WAF HTTP access remained operational.

<details>
<summary><b>View original error</b></summary>
<br>
invalid upstream http://127.0.0.1:8080:
special-use address "127.0.0.1" is not allowed
</details>

⸻

Issue 02 · Nmap DNS Resolver Failure

Stage	Description
Problem	Nmap terminated before completing the scan.
Finding	Internal DNS resolver assertion failure.
Resolution	Disable DNS resolution using -n.
Verification	Subsequent IPv4 and IPv6 scans completed successfully.

<details>
<summary><b>View original error</b></summary>
<br>
nmap: massdns.cc:763:
bool DNS::ResolverImpl::resolve_nsock():
Assertion `new_reqs.empty()' failed.
Aborted (core dumped)
</details>

⸻

Issue 03 · Wazuh Startup Timeout

Stage	Description
Problem	Wazuh Manager failed to start after reboot.
Investigation	Systemd journal and service timeout configuration inspected.
Finding	Startup exceeded the configured timeout.
Outcome	All seven checked services returned to active status.

<details>
<summary><b>View diagnostic commands and findings</b></summary>
<br>
sudo journalctl -u wazuh-manager -b -n 40 --no-pager
sudo systemctl show wazuh-manager wazuh-indexer \
-p Id -p TimeoutStartUSec

Initial startup timeout configuration:

Service	Timeout
Wazuh Manager	45 seconds
Wazuh Indexer	3 minutes

Journal output:

Start operation timed out.
Failed with result 'timeout'.
Failed to start wazuh-manager.service.
</details>

[!WARNING]
Service availability was restored, but the underlying cause of the delayed startup was not conclusively established.

⸻

07 — Post-Reboot Validation

Component	Status
Wazuh Manager	🟢 Active
Wazuh Indexer	🟢 Active
Wazuh Dashboard	🟢 Active
Filebeat	🟢 Active
Apache	🟢 Active
MySQL	🟢 Active
Docker	🟢 Active

<details>
<summary><b>View service verification command</b></summary>
<br>
sudo systemctl is-active \
wazuh-manager \
wazuh-indexer \
wazuh-dashboard \
filebeat \
apache2 \
mysql \
docker
</details>

Regression Testing

Test	Result
IPv4 firewall rules retained	✅
IPv6 firewall rules retained	✅
Docker filtering rules retained	✅
IPv4 port restrictions	✅
IPv6 port restrictions	✅
WAF HTTP availability	✅
Critical service availability	✅

⸻

08 — Evidence

The following evidence is intended to document the implementation and validation process.

ID	Evidence	Filename
E01	Initial IPv4 scan	01-ipv4-before-hardening.png
E02	Final IPv4 scan	02-ipv4-after-hardening.png
E03	Backend access restriction	03-backend-access-blocked.png
E04	WAF HTTP response	04-waf-access-validation.png
E05	IPv6 scan	05-ipv6-validation.png
E06	Persistent firewall rules	06-firewall-persistence.png
E07	Wazuh startup error	07-wazuh-startup-timeout.png
E08	Post-reboot IPv4 scan	08-post-reboot-ipv4.png
E09	Post-reboot IPv6 scan	09-post-reboot-ipv6.png

Evidence directory: evidence/network-isolation/

[!CAUTION]
Session cookies, credentials, private keys and sensitive host information must be removed from screenshots before publication.

⸻

09 — Skills Demonstrated

Security principle	Practical application
Defense in depth	WAF combined with host firewall controls
Network segmentation	Separate laboratory and management interfaces
Least exposure	Restriction of unnecessary accessible services
Management plane protection	Filtering administrative ports
Security control validation	IPv4 and IPv6 Nmap scans
Operational resilience	Persistent rules and post-reboot testing
Troubleshooting	Journal analysis and service recovery

⸻

10 — Limitations & Future Improvements

[!IMPORTANT]
The current configuration reduces exposure but does not constitute complete infrastructure isolation.

* Wazuh, SafeLine and DVWA share the same Ubuntu server.
* Firewall rules implement targeted restrictions rather than a comprehensive default-deny policy.
* Validation covers selected TCP ports, not the complete TCP and UDP port range.
* HTTPS application functionality and certificate validation remain untested.
* End-to-end forwarding isolation requires additional verification.
* Final connectivity of all physical endpoint agents requires confirmation.

Remaining Tasks

* [ ]	Complete physical endpoint connectivity verification.
* [ ]	Validate HTTPS application access.
* [ ]	Perform comprehensive TCP and UDP exposure assessment.
* [ ]	Validate forwarding restrictions end to end.
* [ ]	Document post-hardening VM snapshots.
* [ ]	Integrate WAF security events into Wazuh.
* [ ]	Evaluate separate virtual machines for vulnerable workloads and SIEM infrastructure.

⸻

11 — Conclusion

The implemented security controls reduced the number of open ports within the tested IPv4 TCP port set from nine to two.

Administrative services and direct backend access were restricted while the intended HTTP application path remained operational.

Post-reboot testing confirmed firewall persistence and reproduced the expected port filtering results.

This project demonstrates practical implementation, troubleshooting and validation of network security controls within a SOC home lab.

⸻

Project: SOC Home Lab

Category: Blue Team · Infrastructure Security · Network Hardening

Last updated: December 11, 2026
