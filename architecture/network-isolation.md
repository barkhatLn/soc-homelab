Network Isolation and Security Hardening

1. Overview

Implementation date: December 11, 2026

The objective of this project was to reduce the attack surface of the SOC home lab, isolate the attack simulation environment from the physical home network, and restrict access to administrative services while maintaining application availability through the Web Application Firewall (WAF).

2. Security Objectives

* Isolate Kali Linux from the physical home network.
* Separate attack simulation traffic from management traffic.
* Prevent direct access to the vulnerable DVWA application.
* Restrict access to Wazuh and SafeLine administrative services.
* Apply firewall restrictions to both IPv4 and IPv6 traffic.
* Preserve communication between the Wazuh server and legitimate endpoints.
* Ensure firewall rules persist after a system reboot.

3. Network Architecture

The Ubuntu server uses two network interfaces to separate management traffic from attack simulation traffic.

Interface	Purpose
enp0s3	Management and physical network connectivity
enp0s8	Internal laboratory network
Kali eth0	Attack simulation network

The Ubuntu server is accessible within the laboratory network at 10.10.10.10.

The intended application traffic flow is:

flowchart LR
    K[Kali Linux] --> N[Internal Lab Network]
    N --> W[SafeLine WAF]
    W --> A[Apache / DVWA]
    A --> D[MySQL]
    K -. Blocked .-> A
    K -. Blocked .-> S[Administrative Services]
    M[Management Network] --> S
    E[Physical Endpoints] --> Z[Wazuh Manager]

4. Firewall Implementation

Firewall restrictions were implemented using Linux Netfilter through iptables and ip6tables.

Two firewall chains were used:

* INPUT: controls incoming traffic addressed to the Ubuntu server.
* DOCKER-USER: controls forwarded traffic, including traffic directed to Docker-published services.

Separate IPv4 and IPv6 rules were configured to prevent administrative services from being accessible through the laboratory interface.

4.1 Direct Backend Access Restriction

Direct access to Apache on TCP port 8080 was blocked on both physical and laboratory network interfaces.

sudo iptables -I INPUT -i enp0s3 -p tcp --dport 8080 -j DROP
sudo iptables -I INPUT -i enp0s8 -p tcp --dport 8080 -j DROP

Equivalent IPv6 restrictions were applied using ip6tables.

This prevents direct external access to the Apache backend through these interfaces while preserving the tested application path through SafeLine.

4.2 Administrative Service Protection

Access to administrative and infrastructure ports was restricted on the laboratory interface.

sudo iptables -I INPUT -i enp0s8 -p tcp -m multiport --dports 22,443,1514,1515,9200,9300,9443,55000,65443 -j DROP

Equivalent rules were implemented for IPv6.

4.3 Docker Firewall Restrictions

SafeLine management uses a Docker-published port.

Filtering this traffic required additional rules in the DOCKER-USER chain.

sudo iptables -I DOCKER-USER -i enp0s8 -p tcp -m conntrack --ctorigdstport 9443 -j DROP

The conntrack module was used to match the original destination port before Docker destination NAT.

4.4 Network Forwarding Restrictions

Traffic forwarding between the laboratory and physical network interfaces was restricted.

sudo iptables -I DOCKER-USER -i enp0s8 -o enp0s3 -j DROP
sudo iptables -I DOCKER-USER -i enp0s3 -o enp0s8 -j DROP

Equivalent IPv6 rules were also implemented.

5. Firewall Persistence

The iptables-persistent package was installed to preserve firewall rules across system reboots.

After restarting the Ubuntu server, the IPv4 and IPv6 firewall configurations were inspected using:

sudo iptables -S INPUT
sudo iptables -S DOCKER-USER
sudo ip6tables -S INPUT
sudo ip6tables -S DOCKER-USER

The configured restrictions remained present after reboot.

6. Security Validation

6.1 IPv4 Port Scan

A targeted TCP port scan was performed from Kali Linux.

nmap -n -Pn -sT -p 22,443,1514,1515,8080,8081,8443,9200,9300,9443,55000,65443 10.10.10.10

Results

Port	Service	Before final hardening	After hardening
22	SSH	Open	Filtered
443	Wazuh Dashboard	Open	Filtered
1514	Wazuh agent communication	Open	Filtered
1515	Wazuh agent enrollment	Open	Filtered
8080	Apache / DVWA	Filtered	Filtered
8081	SafeLine HTTP	Open	Open
8443	SafeLine HTTPS	Open	Open
9200	Wazuh Indexer	Closed	Filtered
9300	Indexer transport	Closed	Filtered
9443	SafeLine Management	Open	Filtered
55000	Wazuh API	Open	Filtered
65443	Additional service	Open	Filtered

The initial scan was performed after direct backend access had already been restricted.

Of the twelve tested TCP ports, only the two intended WAF application ports remained open.

6.2 IPv6 Port Scan

An additional TCP port scan was performed against the Ubuntu laboratory interface using its IPv6 link-local address.

nmap -6 -n -Pn -sT -p 22,443,1514,1515,8080,8081,8443,9200,9300,9443,55000,65443 <IPv6-address>%eth0

Results:

* Administrative ports: filtered.
* Apache backend port 8080: filtered.
* WAF ports 8081 and 8443: closed.
* No open TCP ports among the twelve tested ports.

The results were reproduced after a system reboot.

6.3 Direct Backend Access Test

curl -I --max-time 5 http://10.10.10.10:8080/DVWA/

Observed result:

curl: (28) Connection timed out

Direct access to the Apache backend was unsuccessful.

6.4 WAF Application Availability Test

curl -I --max-time 10 -H "Host: dvwa.test" http://10.10.10.10:8081/DVWA/

Observed result:

HTTP/1.1 302 Found
Location: login.php

The response confirmed that the DVWA application remained accessible through the SafeLine reverse proxy.

The test was successfully repeated after reboot.

7. Troubleshooting

7.1 SafeLine Upstream Address Restriction

An attempt was made to configure the Apache upstream using the loopback address 127.0.0.1:8080.

SafeLine rejected the configuration because the loopback address was classified as a prohibited special-use address.

The alternative approach was to restrict direct backend access through interface-specific firewall rules rather than relying on a loopback-only upstream configuration.

7.2 Nmap DNS Resolver Error

The initial Nmap scan terminated with an internal DNS resolver assertion error.

The scan was repeated with the -n option to disable DNS resolution.

The subsequent scans completed successfully.

7.3 Wazuh Startup Timeout

Following a system reboot, the Wazuh Manager failed to start within its configured startup timeout.

The system journal was inspected:

sudo journalctl -u wazuh-manager -b -n 40 --no-pager

The journal reported:

Start operation timed out.
Failed with result 'timeout'.
Failed to start wazuh-manager.service.

The configured startup timeouts were inspected using:

sudo systemctl show wazuh-manager wazuh-indexer -p Id -p TimeoutStartUSec

The initial timeout values were:

Service	Startup timeout
Wazuh Manager	45 seconds
Wazuh Indexer	3 minutes

Following troubleshooting, all seven checked services returned an active status.

The precise underlying cause of the delayed startup was not established.

8. Post-Reboot Service Validation

The following services were checked:

Service	Final status
Wazuh Manager	Active
Wazuh Indexer	Active
Wazuh Dashboard	Active
Filebeat	Active
Apache	Active
MySQL	Active
Docker	Active

Firewall restrictions and HTTP application availability were also successfully retested.

9. Security Principles Applied

* Network segmentation
* Attack surface reduction
* Defense in depth
* Management plane protection
* IPv4 and IPv6 security parity
* Firewall persistence
* Security control validation
* Service availability verification

10. Validation Checklist

* [x]	Laboratory network configured
* [x]	Direct Apache access restricted
* [x]	Administrative ports filtered over IPv4
* [x]	Administrative ports filtered over IPv6
* [x]	Docker management port restricted
* [x]	WAF HTTP application path validated
* [x]	Firewall rules retained after reboot
* [x]	Critical services operational after troubleshooting
* [ ]	Full TCP and UDP exposure assessment
* [ ]	HTTPS application and certificate validation
* [ ]	End-to-end forwarding isolation validation
* [ ]	Final validation of all physical endpoint connections
* [ ]	Post-hardening VM snapshots documented

11. Limitations

This assessment validates the selected TCP ports and the tested HTTP application path.

It does not constitute a comprehensive penetration test or prove complete network isolation.

The firewall uses targeted deny rules rather than a comprehensive default-deny policy.

Wazuh, SafeLine and DVWA currently share the same Ubuntu server. Network filtering does not provide complete workload isolation between these components.

12. Conclusion

The implemented security controls reduced the tested network attack surface while preserving access to DVWA through SafeLine.

Post-reboot testing demonstrated that the configured firewall restrictions remained effective and that the application continued to respond through the intended reverse proxy.

This project demonstrates practical experience in Linux firewall administration, network segmentation, Docker traffic filtering, troubleshooting and security control validation.
