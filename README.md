
# Enterprise Network Security Lab

![Cisco](https://img.shields.io/badge/Cisco-Networking-049FD9?style=for-the-badge&logo=cisco)
![Security](https://img.shields.io/badge/Network-Security-187A70?style=for-the-badge)
![CCNP](https://img.shields.io/badge/Level-CCNP-0078D4?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-In_Development-orange?style=for-the-badge)

## 1. Project Overview

This independent enterprise networking project focuses on designing, implementing, securing and troubleshooting a multi-site network infrastructure.

The project simulates a fictional organization operating across three locations:

- Corporate Headquarters
- Branch Office
- Data Center

The objective is to establish reliable connectivity, secure communication, network segmentation and centralized network monitoring.

## 2. Business Requirements

The fictional organization requires:

- Secure communication between multiple locations.
- Separation of departmental network traffic.
- Dynamic routing between sites.
- Controlled access to internal resources.
- Network redundancy and high availability.
- Centralized monitoring and logging.
- Protection against unauthorized network access.

## 3. Proposed Network Architecture

```mermaid
flowchart TD
    ISP((ISP Network))
    ISP --- HQ[Headquarters Router]
    ISP --- BR[Branch Router]
    ISP --- DC[Data Center Router]

    HQ --- SW1[Headquarters Switch]
    BR --- SW2[Branch Switch]
    DC --- SW3[Data Center Switch]

    SW1 --- IT[IT Department]
    SW1 --- HR[HR Department]
    SW1 --- FIN[Finance Department]

    SW2 --- STAFF[Branch Employees]
    SW2 --- GUEST[Guest Network]

    SW3 --- WEB[Web Server]
    SW3 --- DNS[DNS Server]
    SW3 --- MON[Monitoring Server]

    HQ -. Proposed VPN .- BR
    HQ -. Proposed VPN .- DC
```

## 4. Technologies and Protocols

| Category | Technologies |
|---|---|
| Routing | OSPF, BGP, Static Routing |
| Switching | VLANs, 802.1Q, STP, EtherChannel |
| Network Security | ACLs, Port Security, DHCP Snooping |
| VPN | GRE, IPsec |
| Redundancy | HSRP, Rapid STP |
| Network Services | DHCP, DNS, NAT, NTP |
| Monitoring | SNMP, Syslog |
| Simulation | Cisco Packet Tracer, EVE-NG |
| Documentation | Markdown, Mermaid, GitHub |

## 5. Implementation Roadmap

- [x] Create GitHub repository
- [x] Define project objectives
- [ ] Build network topology
- [ ] Design IP addressing scheme
- [ ] Configure VLANs and trunking
- [ ] Configure inter-VLAN routing
- [ ] Implement OSPF
- [ ] Implement BGP
- [ ] Configure NAT and DHCP
- [ ] Establish VPN connectivity
- [ ] Implement access control lists
- [ ] Configure Layer 2 security
- [ ] Implement network redundancy
- [ ] Configure SNMP and Syslog
- [ ] Perform connectivity testing
- [ ] Perform security validation
- [ ] Document troubleshooting scenarios
- [ ] Publish final configurations

## 6. Repository Structure

The following structure will be created during implementation:

    enterprise-network-security-lab/
    ├── README.md
    ├── architecture/
    ├── configurations/
    │   ├── routers/
    │   └── switches/
    ├── documentation/
    ├── packet-tracer/
    ├── screenshots/
    ├── testing/
    └── troubleshooting/

## 7. Testing and Validation

The completed network will be evaluated against:

- End-to-end connectivity
- Routing protocol convergence
- VLAN isolation
- Access control enforcement
- VPN connectivity
- Network failover
- Monitoring and logging
- Security policy effectiveness

Actual test results will be documented after implementation.

## 8. Security and Confidentiality

This project is independently developed for educational and professional portfolio purposes.

All network designs, IP addresses, configurations and organizational scenarios are created specifically for this personal lab.

No employer-owned configurations, confidential information, production network details or proprietary documentation are included.

## 9. Author

**Chirag Sharma**

IT Infrastructure and Cybersecurity Professional

- Cisco CCNA
- Microsoft AZ-104
- Microsoft AZ-305
- Pursuing CCNP Enterprise

GitHub: https://github.com/chiragsharma-it

---

*Design. Implement. Secure. Validate.*
