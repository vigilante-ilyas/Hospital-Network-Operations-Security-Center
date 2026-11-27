# Hospital Network Operations & Security Center (HNOSC)

![Status](https://img.shields.io/badge/Project-In%20Development-blue)
![Platform](https://img.shields.io/badge/Platform-Cisco%20Packet%20Tracer-green)
![Domain](https://img.shields.io/badge/Domain-Network%20Operations-orange)

## Project Overview

The Hospital Network Operations & Security Center (HNOSC) is an independent, hands-on network engineering project designed to simulate the IT infrastructure of a healthcare organization.

The project focuses on network deployment, departmental segmentation, routing, infrastructure monitoring, network security, incident management and troubleshooting.

## Project Objectives

- Design a functional hospital network infrastructure.
- Implement departmental network segmentation.
- Configure Cisco routers and switches.
- Establish secure and reliable network communication.
- Simulate, investigate and resolve network incidents.
- Develop practical Network Operations Center (NOC) engineering skills.
- Maintain professional technical documentation.

## Technologies and Skills

- Cisco Packet Tracer
- Cisco IOS CLI
- TCP/IP and IPv4 addressing
- LAN and Ethernet networking
- VLAN segmentation
- IEEE 802.1Q trunking
- Router-on-a-Stick architecture
- Inter-VLAN routing
- HTTP services
- ICMP and ARP
- Network troubleshooting
- Root Cause Analysis (RCA)
- Incident management
- GitHub documentation

## Network Infrastructure

| Device | Model | Function |
|---|---|---|
| Hospital-R1 | Cisco 2911 | Inter-VLAN routing |
| Hospital-SW1 | Cisco 2960 | Network switching |
| HMS-Server | Server-PT | Hospital web services |
| Doctor-PC-1 | PC-PT | Cardiology workstation |
| Doctor-PC-2 | PC-PT | Emergency workstation |
| Doctor-PC-3 | PC-PT | Administration workstation |

## Network Addressing Plan

| VLAN | Department | Subnet | Default Gateway |
|---|---|---|---|
| 10 | Cardiology | 192.168.10.0/24 | 192.168.10.1 |
| 20 | Emergency | 192.168.20.0/24 | 192.168.20.1 |
| 30 | Administration | 192.168.30.0/24 | 192.168.30.1 |
| 40 | Laboratory | 192.168.40.0/24 | 192.168.40.1 |
| 50 | Servers | 192.168.50.0/24 | 192.168.50.1 |
| 60 | NOC Management | 192.168.60.0/24 | 192.168.60.1 |

### Endpoint Configuration

| Device | IP Address | Switch Port | VLAN |
|---|---|---|---|
| Doctor-PC-1 | 192.168.10.11 | Fa0/1 | 10 |
| Doctor-PC-2 | 192.168.20.12 | Fa0/2 | 20 |
| Doctor-PC-3 | 192.168.30.13 | Fa0/3 | 30 |
| HMS-Server | 192.168.50.100 | Fa0/4 | 50 |

VLANs 40 and 60 are provisioned for future infrastructure expansion.

## Phase 01 — Network Infrastructure Deployment

**Status: Completed**

- Designed a star network topology.
- Deployed a Cisco switch, three workstations and a hospital server.
- Configured static IPv4 addressing.
- Verified network connectivity using ICMP.
- Deployed a simulated Hospital Management System web portal.
- Tested HTTP connectivity from all three workstations.

### Initial Network Topology

![Network Topology](screenshots/01-network-topology.png)

### Static IP Configuration

![IP Configuration](screenshots/02-static-ip-configuration.png)

### Connectivity Verification

![Connectivity Test](screenshots/03-connectivity-test.png)

### HTTP Server Configuration

![HTTP Server](screenshots/04-http-server.png)

### Hospital Management System Portal

![Hospital Portal](screenshots/05-hospital-portal.png)

## Incident Management — INC-001

**Incident:** Workstation unable to access hospital server.

**Root Cause:** Incorrect IPv4 subnet configuration.

### Investigation

- Verified physical network connectivity.
- Investigated endpoint IP configuration.
- Performed ICMP connectivity tests.
- Identified a subnet mismatch.
- Restored the correct IPv4 configuration.
- Collected troubleshooting and restoration evidence.

### Incorrect IP Configuration

![Incorrect IP](screenshots/06-incident-incorrect-ip.png)

### Connectivity Failure

![Failed Ping](screenshots/07-incident-failed-ping.png)

### Incident Resolution

![Incident Resolved](screenshots/08-incident-resolved.png)

[View Incident Reports](incident-reports/)

## Phase 02 — VLAN Segmentation

**Status: Completed**

- Configured six departmental VLANs.
- Assigned switch access ports to appropriate VLANs.
- Configured descriptive interface names.
- Verified switch interface operational status.
- Tested departmental isolation before implementing routing.

### Default Switch Configuration

![Default VLAN](screenshots/09-default-vlan-configuration.png)

### Departmental VLAN Creation

![VLAN Creation](screenshots/10-hospital-vlan-creation.png)

### VLAN Port Assignment

![Port Assignment](screenshots/11-vlan-port-assignment.png)

### Switch Interface Verification

![Interface Status](screenshots/12-switch-interface-status.png)

### Pre-Routing Isolation Test

![VLAN Isolation](screenshots/13-inter-vlan-isolation-test.png)

## Phase 03 — Inter-VLAN Routing

**Status: Completed**

- Deployed a Cisco 2911 router.
- Implemented Router-on-a-Stick architecture.
- Configured IEEE 802.1Q trunking.
- Created six router subinterfaces.
- Configured departmental default gateways.
- Verified router interface operational status.
- Validated inter-VLAN network connectivity.
- Tested application-level communication across VLANs.

### Trunk Configuration

![Trunk Configuration](screenshots/14-switch-trunk-configuration.png)

### Router Subinterfaces

![Router Subinterfaces](screenshots/15-router-subinterface-configuration.png)

### Inter-VLAN Connectivity Test

![Inter-VLAN Connectivity](screenshots/16-inter-vlan-connectivity-test.png)

### Application-Level Connectivity

![Hospital Portal Across VLANs](screenshots/17-inter-vlan-hospital-portal.png)

## Network Performance Validation

| Source | Destination | Packet Loss | Result |
|---|---|---|---|
| Cardiology | Emergency | 0% | PASS |
| Cardiology | Administration | 0% | PASS |
| Cardiology | HMS-Server | 0% | PASS |
| Cardiology | HMS Web Portal | N/A | PASS |

ICMP results were recorded after initial ARP resolution.

Hospital portal address: `http://192.168.50.100`

## Project Roadmap

- [x] Network infrastructure deployment
- [x] Static IPv4 addressing
- [x] Hospital web server deployment
- [x] Network incident simulation and troubleshooting
- [x] Departmental VLAN segmentation
- [x] IEEE 802.1Q trunking
- [x] Inter-VLAN routing
- [ ] DHCP configuration
- [ ] DNS configuration
- [ ] Access Control Lists (ACLs)
- [ ] Switch port security
- [ ] Network redundancy and STP
- [ ] Network monitoring and SNMP
- [ ] Centralized Syslog
- [ ] Advanced incident simulations
- [ ] Network operations documentation and SOPs

## Project Files

- [Network Topology Files](network-topology/)
- [Completed Inter-VLAN Routing Lab](network-topology/HNOSC-Phase03-InterVLAN-Routing.pkt)
- [Technical Screenshots](screenshots/)
- [Incident Reports](incident-reports/)

## Professional Relevance

This project demonstrates practical competencies relevant to:

- Network Operations Center Engineer
- Junior Network Engineer
- Network Support Engineer
- IT Infrastructure Support Engineer
- IT Support Specialist

## Author

**Muhammad Ilyas Qureshi**

BS Computer Science

Aspiring Network Operations and Cybersecurity Professional

[GitHub Profile](https://github.com/vigilante-ilyas)

## Disclaimer

This is an independent educational network simulation. It does not represent the actual infrastructure of any hospital or healthcare institution. All devices, departments and services are simulated. No real patient information is used.

---

*Building reliable, secure and operationally resilient network infrastructure.
