
# Hospital Network Operations & Security Center (HNOSC)

![Project Status](https://img.shields.io/badge/Project-Completed-brightgreen)
![Platform](https://img.shields.io/badge/Platform-Cisco%20Packet%20Tracer-blue)
![Domain](https://img.shields.io/badge/Domain-Network%20Operations-orange)
![Security](https://img.shields.io/badge/Security-ACL%20%7C%20Port%20Security-red)

## 1. Project Overview

The Hospital Network Operations & Security Center (HNOSC) is an independent, hands-on healthcare network infrastructure simulation designed to demonstrate practical skills in network engineering, network operations, infrastructure security, monitoring, troubleshooting, and incident response.

The project simulates a hospital network with departmental segmentation, centralized services, access control, redundant switch connections, and centralized network monitoring.

It was developed using Cisco Packet Tracer as a practical portfolio project for Network Operations Center (NOC), Network Engineer, and IT Infrastructure Support roles.

## 2. Final Network Architecture

![Final Hospital Network Topology](screenshots/60-final-hospital-network-topology.png)

### Infrastructure Components

| Component | Quantity | Function |
|---|---:|---|
| Cisco 2911 Router | 1 | Inter-VLAN routing, DHCP and ACLs |
| Cisco 2960 Switch | 2 | VLAN segmentation, switching and redundancy |
| Hospital Server | 1 | HTTP, DNS, SNMP management and Syslog |
| Authorized Workstations | 4 | Departmental network access |

## 3. Technologies Implemented

- IPv4 addressing and subnetting
- Cisco IOS configuration
- VLAN segmentation
- IEEE 802.1Q trunking
- Router-on-a-Stick architecture
- Inter-VLAN routing
- DHCP configuration and troubleshooting
- DNS configuration and resolution
- HTTP server configuration
- Extended Access Control Lists (ACLs)
- Sticky MAC address port security
- Spanning Tree Protocol (STP)
- Redundant switch links and automatic failover
- Dedicated network management VLAN
- SNMP read-only monitoring
- Centralized Syslog collection
- Network incident simulation and recovery
- Root cause analysis and technical documentation

## 4. VLAN Architecture

| VLAN ID | Department | Network | Gateway |
|---|---|---|---|
| 10 | Cardiology | 192.168.10.0/24 | 192.168.10.1 |
| 20 | Emergency | 192.168.20.0/24 | 192.168.20.1 |
| 30 | Administration | 192.168.30.0/24 | 192.168.30.1 |
| 40 | Laboratory | 192.168.40.0/24 | 192.168.40.1 |
| 50 | Servers | 192.168.50.0/24 | 192.168.50.1 |
| 60 | NOC Management | 192.168.60.0/24 | 192.168.60.1 |

VLAN 40 is provisioned for future laboratory workstations.

## 5. IP Addressing Plan

| Device | IP Address | Assignment |
|---|---|---|
| Doctor-PC-1 | 192.168.10.21 | DHCP |
| Doctor-PC-2 | 192.168.20.21 | DHCP |
| Doctor-PC-3 | 192.168.30.21 | DHCP |
| Emergency-PC-2 | 192.168.20.22 | DHCP |
| HMS-Server | 192.168.50.100 | Static |
| Hospital-SW1 | 192.168.60.2 | Static |
| Hospital-SW2 | 192.168.60.3 | Static |
| Hospital-R1 Management | 192.168.60.1 | Static |

All networks use a 255.255.255.0 subnet mask. Workstation addresses represent the DHCP leases observed during testing.

## 6. Implementation Phases

| Phase | Implementation | Status |
|---|---|---|
| 01 | Basic network infrastructure and connectivity | Completed |
| 02 | Departmental VLAN segmentation | Completed |
| 03 | Trunking and inter-VLAN routing | Completed |
| 04 | Dynamic IP addressing using DHCP | Completed |
| 05 | DNS and hospital web services | Completed |
| 06 | Extended ACL configuration | Completed |
| 07 | Port security and unauthorized device detection | Completed |
| 08 | Network redundancy and STP failover | Completed |
| 09 | SNMP monitoring and centralized Syslog | Completed |
| 10 | Final infrastructure validation | Completed |

## 7. Hospital Management System Portal

A simulated internal hospital web portal was deployed on HMS-Server.

- Server IP: 192.168.50.100
- Internal hostname: hms.hospital.local
- Protocol: HTTP
- DNS: Internal DNS server

The portal represents clinical service availability in a simulated environment. It does not contain actual patient records or functional clinical applications.

![Hospital Portal](screenshots/58-final-hospital-service-validation.png)

## 8. Network Security

### Extended Access Control Lists

An inbound extended ACL was implemented on the Cardiology router subinterface to:

- Permit DHCP requests.
- Permit DNS requests to the designated server.
- Permit HTTP access to the hospital portal.
- Deny other IP traffic entering through that subinterface.

Testing confirmed that Cardiology workstations could resolve the hospital hostname while unauthorized inter-VLAN ICMP traffic was blocked.

![ACL Validation](screenshots/59-final-security-validation.png)

### Switch Port Security

Port security was implemented on Hospital-SW1 FastEthernet0/1 using:

- Maximum one authorized MAC address.
- Sticky MAC address learning.
- Shutdown violation mode.

An unauthorized workstation was connected to the secured port, triggering a security violation and automatic port shutdown.

![Port Security Violation](screenshots/37-port-security-violation.png)

The authorized workstation was subsequently reconnected, the port recovered, and DNS connectivity verified.

![Port Recovery](screenshots/38-port-security-recovery.png)

## 9. Network Redundancy and STP

Two redundant trunk links were established between Hospital-SW1 and Hospital-SW2.

Hospital-SW1 was configured as the preferred STP Root Bridge for the hospital VLANs.

| Interface | Normal STP Role |
|---|---|
| Hospital-SW2 Fa0/23 | Root Forwarding |
| Hospital-SW2 Fa0/24 | Alternate Blocking |

The primary connection was intentionally disabled to simulate a link failure.

STP automatically activated the backup connection. Connectivity to the hospital server was successfully verified following convergence.

![STP Failover](screenshots/44-stp-failover-verification.png)

![Post-Failover Connectivity](screenshots/45-post-failover-connectivity.png)

The primary link was subsequently restored and normal redundancy verified.

## 10. Network Operations and Monitoring

### Dedicated Management Network

VLAN 60 was configured for network device management.

Management connectivity between the router and both switches was verified through ICMP testing.

### SNMP Monitoring

Read-only SNMP monitoring was configured on all three network devices.

The MIB Browser successfully retrieved device hostnames and router uptime remotely.

| Device | Management IP | SNMP Retrieval |
|---|---|---|
| Hospital-R1 | 192.168.60.1 | Successful |
| Hospital-SW1 | 192.168.60.2 | Successful |
| Hospital-SW2 | 192.168.60.3 | Successful |

![SNMP Router Monitoring](screenshots/51-snmp-router-monitoring.png)

![SNMP Uptime Monitoring](screenshots/52-snmp-router-uptime.png)

SNMPv1 was used for successful polling within the simulation. SNMPv3 is recommended for production deployments.

### Centralized Syslog

All three network devices were configured to forward Syslog messages to HMS-Server.

- Syslog server: 192.168.50.100
- Destination port: UDP 514
- Centralized event collection verified from all three devices.

![Centralized Syslog](screenshots/54-centralized-syslog-verification.png)

A simulated interface failure also produced LINK and LINEPROTO events in the switch CLI.

![Interface Failure Logs](screenshots/56-switch-interface-failure-logs.png)

Centralized log delivery was verified, although the specific remote interface failure message could not be conclusively inspected in the Syslog interface.

## 11. Incident Response and Troubleshooting

| Incident | Root Cause | Resolution | Status |
|---|---|---|---|
| INC-001: Workstation connectivity failure | Incorrect IP subnet | Corrected IP configuration | Resolved |
| INC-002: Unauthorized network device | Unauthorized MAC address | Port shutdown, authorized device reconnection and manual recovery | Resolved |
| INC-003: Primary trunk failure | Simulated interface shutdown | STP failover and primary link restoration | Resolved |
| INC-004: SNMP request timeout | Exact cause unconfirmed | Verified reachability, re-entered community string and changed SNMP version | Resolved |

### Troubleshooting Methodology

1. Identify the reported issue.
2. Verify physical and logical connectivity.
3. Inspect IP configuration and network services.
4. Review device configuration and operational logs.
5. Isolate the probable root cause.
6. Implement corrective action.
7. Verify service restoration.
8. Document the incident and supporting evidence.

## 12. Final Validation Results

| Test | Observed Result |
|---|---|
| DHCP address assignment | Passed |
| DNS hostname resolution | Passed |
| Inter-VLAN routing | Passed |
| Hospital HTTP portal access | Passed |
| Unauthorized Cardiology ICMP traffic | Blocked |
| Authorized DNS traffic | Permitted |
| Unauthorized MAC address detection | Passed |
| Port security recovery | Passed |
| STP loop prevention | Passed |
| Automatic redundant link activation | Passed |
| Post-failover connectivity | 0% packet loss |
| Management VLAN connectivity | Passed |
| SNMP hostname retrieval | Passed |
| SNMP uptime retrieval | Passed |
| Centralized Syslog collection | Passed |
| Local interface failure detection | Passed |
| Primary link restoration | Passed |

## 13. Project Files

- [Final Cisco Packet Tracer Project](network-topology/HNOSC-Final-Project.pkt)
- [Implementation Screenshots](screenshots/)
- [Network Topology Files](network-topology/)
- [Incident Reports](incident-reports/)

To explore the simulation, download the final .pkt file and open it using Cisco Packet Tracer.

## 14. Practical Skills Demonstrated

### Network Engineering

- Network infrastructure design
- Cisco router and switch configuration
- VLAN planning and IP addressing
- Inter-VLAN routing
- Layer 2 redundancy

### Network Operations

- Device availability monitoring
- SNMP-based information retrieval
- Centralized event collection
- Network fault isolation
- Connectivity troubleshooting
- Service restoration verification

### Network Security

- Traffic filtering using extended ACLs
- MAC-based access restrictions
- Unauthorized device detection
- Security incident recovery
- Logical network segmentation

## 15. Project Limitations and Future Improvements

This project is an educational simulation rather than a production-ready hospital network.

Current limitations include:

- Single router and server remain potential single points of failure.
- Redundancy is implemented at the switch-link level.
- ACL restrictions are implemented for the Cardiology VLAN.
- Port security is demonstrated on one workstation access port.
- SNMP monitoring uses a legacy protocol within the simulator.
- Monitoring is manually performed rather than continuously automated.

Future improvements:

- Redundant routers and servers
- SNMPv3 and secure management access
- Enterprise firewall integration
- Comprehensive inter-department security policies
- NTP and synchronized event timestamps
- Automated monitoring dashboards
- SIEM integration
- High availability and disaster recovery planning

## 16. Author

**Muhammad Ilyas Qureshi**

Bachelor of Science in Computer Science

Career interests: Network Operations, Network Engineering, IT Infrastructure and Cybersecurity.

GitHub: https://github.com/vigilante-ilyas

## Disclaimer

HNOSC is an independently developed educational project created using Cisco Packet Tracer. It is not affiliated with any hospital or healthcare institution and does not represent an actual hospital's network infrastructure. No real patient data or confidential organizational information is used.
