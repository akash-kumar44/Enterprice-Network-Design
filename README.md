# Enterprise Network Design – LANs & Routing Case Study (Cisco Packet Tracer)

## Overview

This repository contains a complete **enterprise network design and implementation** developed as part of the **LANs and Routing (Spring 2025)** subject at the University of Technology Sydney (UTS).

The network was designed and implemented using **Cisco Packet Tracer** and is based on a realistic enterprise case study involving multiple geographic sites. The project focuses on IPv4 addressing, VLAN-based switching, dynamic routing, redundancy, and NAT, following industry-standard networking practices.

---

## Scenario Summary

The network represents **GreenHorizon Enterprises**, operating in the **Blue Mountains region**, with three interconnected sites:

- **Katoomba Hub** – Main data centre with dual ISP connectivity  
- **Leura Farm** – Smart agriculture research facility  
- **Blackheath Gateway** – Eco-tourism portal and disaster recovery site  

Each site has different operational and security requirements, which are addressed using VLAN segmentation, routing policies, and controlled internet access.

---

## Network Technologies Implemented

### IPv4 Addressing
- Designed a **VLSM-based IPv4 addressing scheme**
- Efficient utilisation of private address space
- Route aggregation considered in design
- Static IPv4 addressing for all devices and hosts

### Switching & VLANs
- VLAN-based logical segmentation to reduce broadcasts and improve security
- Implemented VLANs:
  - **VLAN 10** – User / Public Services
  - **VLAN 20** – Private / Backend Services
  - **VLAN 99** – Management VLAN
- **802.1Q trunking** between switches and routers
- **Native VLAN configured as VLAN 555**
- Default VLAN 1 and unknown VLANs blocked on trunk links
- Switch Virtual Interfaces (SVIs) configured for management

### Inter-VLAN Routing
- Router-on-a-Stick configuration
- Router sub-interfaces used as default gateways for VLANs
- Verified inter-VLAN connectivity

### Routing
- **OSPFv2 (single-area)** implemented for internal network routing
- Static default route configured and redistributed into OSPF
- OSPF neighbours and routing tables verified

### ISP Redundancy
- Two ISP connections configured:
  - Primary ISP link
  - Secondary ISP link using **floating static routing**
- Automatic failover implemented without manual intervention
- End-to-end connectivity maintained during link failure

### Network Address Translation (NAT)
- **Dynamic NAT with overload (PAT)** for internal users
- **Static NAT** configured for a core server
- NAT functionality preserved across both ISP links
- Verified inbound and outbound internet access

---

## Verification & Testing

Network functionality was verified using both configuration inspection and live testing, including:

- `show ip route`
- `show ip ospf neighbor`
- `show ip nat translations`
- VLAN and trunk verification
- Inter-VLAN ping tests
- Internet connectivity via simulated ISP loopback (`11.11.11.11`)
- ISP failover testing

All required features were successfully implemented and validated.

---

## Project Files

- **Packet Tracer File**
  - Complete enterprise network topology and configurations
- **IPv4 Addressing Tables**
  - Subnetting, device interfaces, and host addressing
- **Demonstration Video** (academic submission reference)

---

## Skills Demonstrated

- Enterprise network design and planning
- IPv4 subnetting and VLSM
- VLAN creation and trunking
- Inter-VLAN routing
- OSPFv2 configuration and troubleshooting
- Static and floating static routing
- NAT (static and dynamic with overload)
- Network verification and troubleshooting

---

## Network Topology Diagram


## Notes

This project was completed as part of an academic assessment but follows **real-world enterprise networking design principles**.  
All configurations were implemented manually to demonstrate a strong understanding of core LAN and routing concepts.

---

## Author

**Akash Kumar**  
Master of Information Technology (Cybersecurity)  
University of Technology Sydney (UTS)

