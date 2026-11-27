# Hospital Network Operations & Security Center (HNOSC)

## Project Overview

A hands-on healthcare network infrastructure simulation designed to demonstrate practical skills in network engineering, infrastructure administration, NOC operations and technical troubleshooting.

The project simulates a hospital IT environment using Cisco Packet Tracer.

## Current Implementation

- Star topology using a Cisco Catalyst 2960 switch.
- IPv4 addressing and subnet configuration.
- Ethernet connectivity and network verification.
- Simulated Hospital Management System web portal.
- HTTP service configuration and testing.
- Network incident investigation and root cause analysis.

## Network Addressing Plan

| Device | IPv4 Address |
|---|---|
| Doctor-PC-1 | 192.168.10.11 |
| Doctor-PC-2 | 192.168.10.12 |
| Doctor-PC-3 | 192.168.10.13 |
| HMS-Server | 192.168.10.100 |

Network: 192.168.10.0/24

## Incident Management

**INC-001 — Workstation unable to access HMS**

- Identified a workstation-specific connectivity failure.
- Investigated physical connectivity and IP configuration.
- Identified an incorrect subnet assignment.
- Documented corrective actions and preventive recommendations.

## Practical Implementation & Evidence

### 1. Hospital Network Topology

Baseline hospital LAN connecting three clinical workstations
and an HMS server through a Cisco Catalyst 2960 switch.

![Hospital Network Topology](screenshots/01-network-topology.png)

### 2. IPv4 Configuration

Static IPv4 addressing using the 192.168.10.0/24 subnet.

![IP Configuration](screenshots/02-static-ip-configuration.png)

### 3. Network Connectivity Verification

ICMP testing between the clinical workstation and HMS server.

![Connectivity Test](screenshots/03-connectivity-test.png)

### 4. HTTP Service Configuration

Deployment of the simulated hospital web service.

![HTTP Configuration](screenshots/04-http-server.png)

### 5. Hospital Management System Portal

Application accessibility testing from clinical workstations.

![Hospital Portal](screenshots/05-hospital-portal.png)

## Incident Case Study — INC-001

### Root Cause Identification

Incorrect static IP configuration placed a workstation
in a different subnet.

![Incorrect IP](screenshots/06-incident-incorrect-ip.png)

### Failure Verification

Connectivity testing during the simulated incident.

![Failed Ping](screenshots/07-incident-failed-ping.png)

### Service Restoration

Connectivity verification following corrective action.

![Incident Resolved](screenshots/08-incident-resolved.png)

## Project Files

- [Packet Tracer Network Files](network-topology/)
- [Incident Reports](incident-reports/)
- [Practical Evidence](screenshots/)



## Technologies

- Cisco Packet Tracer
- Cisco Catalyst 2960
- IPv4 and subnetting
- Ethernet
- ICMP
- HTTP
- ARP

## Project Roadmap

- [x] Basic network infrastructure
- [x] Static IP addressing
- [x] Network connectivity testing
- [x] HTTP service deployment
- [x] Initial incident investigation
- [ ] VLAN configuration and trunking
- [ ] Inter-VLAN routing
- [ ] DHCP and DNS services
- [ ] Network redundancy
- [ ] Access control and network security
- [ ] Network monitoring and alerting
- [ ] Advanced incident management

## Project Status

Active development — November 2026.

## Disclaimer

This is an independent educational simulation. It does not represent an actual hospital's infrastructure and contains no real patient data.
