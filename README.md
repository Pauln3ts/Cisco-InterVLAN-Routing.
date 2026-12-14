# Cisco Inter-VLAN Routing Using Router-on-a-Stick

## Project Overview

This project demonstrates Inter-VLAN Routing using Cisco Packet Tracer and the Router-on-a-Stick method.

The network uses a Cisco 2911 router and a Cisco 2960 switch to enable communication between three separate VLANs: ADMIN, SALES, and IT-SUPPORT.

## Network Topology

![Network Topology](Screenshots/01-Network-Topology.png)

## Network Design

| VLAN | Department | Network | Default Gateway |
|---|---|---|---|
| 10 | ADMIN | 192.168.10.0/24 | 192.168.10.1 |
| 20 | SALES | 192.168.20.0/24 | 192.168.20.1 |
| 30 | IT-SUPPORT | 192.168.30.0/24 | 192.168.30.1 |

Each department has two PCs connected to the switch through access ports. The switch connects to the router using an 802.1Q trunk.

## Technologies and Concepts

- Cisco Packet Tracer
- VLAN creation and assignment
- Access port configuration
- 802.1Q trunking
- Router-on-a-Stick
- Inter-VLAN routing
- Basic Cisco device security
- Network connectivity verification

## Repository Structure

- `Cisco-InterVLAN-Routing.pkt` — Packet Tracer project file.
- `Configuration/` — Device configuration commands, PC addressing and verification commands.
- `Screenshots/` — Network topology, device configurations and verification screenshots.

## Configuration

The configuration reference files are available in the [Configuration](Configuration/) folder.

## Screenshots and Verification

Screenshots of the topology, VLANs, trunk configuration, router interfaces and connectivity tests are available in the [Screenshots](Screenshots/) folder.

## Project Objective

The objective of this project is to understand how VLANs separate departments into different broadcast domains and how a router enables communication between those VLANs.

---

**Lab Environment:** Cisco Packet Tracer  
**Routing Method:** Router-on-a-Stick  
**VLANs:** 10, 20 and 30
