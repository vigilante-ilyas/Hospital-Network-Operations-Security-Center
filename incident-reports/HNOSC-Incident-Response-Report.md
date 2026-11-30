# HNOSC — Network Incident Response Report

**Prepared by:** Muhammad Ilyas Qureshi  
**Environment:** Cisco Packet Tracer  
**Project:** Hospital Network Operations & Security Center  
**Classification:** Educational Infrastructure Simulation

## INC-001 — Workstation Connectivity Failure

**Category:** IP configuration  
**Status:** Resolved

**Incident:** Doctor-PC-3 was unable to communicate with the hospital server despite an operational physical connection.

**Root cause:** The workstation was incorrectly assigned an IP address belonging to a different subnet.

**Investigation:**
- Verified physical connectivity.
- Inspected workstation IP configuration.
- Performed ICMP connectivity tests.
- Identified the subnet mismatch.

**Corrective action:** Restored the workstation to its correct subnet.

**Resolution:** Network connectivity was restored.

**Evidence:** Screenshots 06–08.

**Preventive recommendation:** Use centrally managed DHCP and standardized IP addressing.

## INC-002 — Unauthorized Network Device

**Category:** Network access security  
**Status:** Resolved

**Incident:** An unauthorized workstation was connected to Hospital-SW1 FastEthernet0/1.

**Detection:**
- DHCP request failed.
- Port status changed to Secure-shutdown.
- Security violation counter increased to 1.
- Unauthorized MAC address: 0010.113A.AD54.

**Root cause:** The connected device's MAC address did not match the authorized sticky MAC address.

**Corrective action:**
1. Disconnected the unauthorized device.
2. Reconnected the authorized workstation.
3. Executed shutdown and no shutdown on the affected interface.
4. Verified port security status.
5. Tested DNS connectivity.

**Resolution:** Port status returned to Secure-up. DNS connectivity was restored without disabling port security.

**Evidence:** Screenshots 36–39.

**Preventive recommendation:** Extend access-layer security and consider enterprise 802.1X authentication.

## INC-003 — Primary Trunk Link Failure

**Category:** Network availability  
**Status:** Resolved

**Incident:** The primary trunk connection between Hospital-SW1 and Hospital-SW2 was intentionally disabled.

**Affected interface:** Hospital-SW2 FastEthernet0/23.

**Root cause:** Simulated administrative interface shutdown.

**Investigation:**
- Verified initial connectivity with 0% packet loss.
- Disabled the primary interface.
- Inspected the STP forwarding state.
- Confirmed activation of the alternate interface, FastEthernet0/24.

**Recovery:**
- Verified server connectivity through the backup link.
- Observed 0% packet loss after STP convergence.
- Restored the primary interface.
- Confirmed normal STP forwarding and blocking roles.

**Monitoring:** A subsequent incident simulation produced LINK and LINEPROTO events in the switch CLI. Centralized Syslog delivery was verified, but the specific remote failure message could not be conclusively inspected.

**Evidence:** Screenshots 41–46 and 55–57.

**Preventive recommendation:** Maintain redundant paths and implement continuous availability monitoring.

## INC-004 — SNMP Monitoring Timeout

**Category:** Network monitoring  
**Status:** Resolved

**Incident:** The SNMP MIB Browser failed to retrieve information from Hospital-SW1.

**Investigation:**
- Verified IP reachability with 0% packet loss.
- Inspected the destination IP and UDP port.
- Reviewed the SNMP community and version settings.

**Corrective action:**
- Re-entered the read-only community string.
- Changed the MIB Browser from SNMPv2 to SNMPv1.
- Repeated the SNMP GET request.

**Resolution:** Successfully retrieved hostnames from all three network devices and router uptime.

**Root cause:** Not conclusively isolated because both the community string and protocol version were changed before the successful test.

**Evidence:** Screenshots 47–52.

**Preventive recommendation:** Standardize SNMP configuration and use authenticated, encrypted SNMPv3 in production.

## Incident Summary

| Incident | Category | Status |
|---|---|---|
| INC-001 | IP connectivity | Resolved |
| INC-002 | Network security | Resolved |
| INC-003 | Network availability | Resolved |
| INC-004 | Network monitoring | Resolved |

All incidents were simulated in an independent educational environment. No actual hospital infrastructure or patient information was affected.
