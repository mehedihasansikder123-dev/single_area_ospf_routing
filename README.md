# Multi-Router Network Topology using Cisco Packet Tracer

A Cisco Packet Tracer networking project that connects three local area networks through three routers. The topology is designed to demonstrate inter-router communication, LAN-to-LAN connectivity, and basic network troubleshooting.

## Topology Diagram

<img width="870" height="343" alt="image" src="https://github.com/user-attachments/assets/08bbe92d-93fc-476b-9cef-958e7429541c" />


---

## Table of Contents

- [Project Overview](#project-overview)
- [Objectives](#objectives)
- [Devices Used](#devices-used)
- [Topology Description](#topology-description)
- [IP Addressing Plan](#ip-addressing-plan)
- [Configuration Steps](#configuration-steps)
- [Testing and Verification](#testing-and-verification)
- [Expected Result](#expected-result)
- [Project Structure](#project-structure)
- [Requirements](#requirements)
- [Notes](#notes)
- [Future Improvements](#future-improvements)

---

## Project Overview

This project builds a small multi-router network using Cisco Packet Tracer. Three routers form an interconnected backbone, and each router serves a separate LAN segment through a switch.

The network contains:

- **3 routers**
- **3 switches**
- **3 PCs**
- **3 LAN segments**
- **3 inter-router links**

The main goal is to configure the devices so that PCs in different LANs can communicate successfully.

---

## Objectives

- Design a multi-router network topology
- Connect multiple LAN segments through routers
- Configure router and PC IP addresses
- Configure routing between different networks
- Verify connectivity using ping and routing tables
- Practice basic network troubleshooting in Cisco Packet Tracer

---

## Devices Used

| Device | Name | Purpose |
|---|---|---|
| Router | Router0 | Connects the upper LAN and router backbone |
| Router | Router1 | Connects the left LAN and router backbone |
| Router | Router2 | Connects the lower-right LAN and router backbone |
| Switch | Switch0 | Connects PC0 to Router1 |
| Switch | Switch2 | Connects PC2 to Router0 |
| Switch | Switch1 | Connects PC1 to Router2 |
| PC | PC0 | End device in LAN 1 |
| PC | PC1 | End device in LAN 3 |
| PC | PC2 | End device in LAN 2 |

---

## Topology Description

### Router Backbone

The three routers are interconnected to form a full-mesh router backbone:

```text
Router0 ───────── Router1
   │                 │
   │                 │
Router2 ─────────────┘
```

Inter-router links:

- Router0 ↔ Router1
- Router0 ↔ Router2
- Router1 ↔ Router2

### LAN Segments

| LAN | Connected Devices |
|---|---|
| LAN 1 | PC0 → Switch0 → Router1 |
| LAN 2 | PC2 → Switch2 → Router0 |
| LAN 3 | PC1 → Switch1 → Router2 |

---

## IP Addressing Plan

> The topology image does not include IP addresses. The following plan is a suggested example only. Replace it with the actual values used in your Packet Tracer file.

### LAN Networks

| Network | Suggested Subnet | Router Interface | Suggested PC IP |
|---|---|---|---|
| LAN 1 | 192.168.10.0/24 | Router1: 192.168.10.1 | PC0: 192.168.10.10 |
| LAN 2 | 192.168.20.0/24 | Router0: 192.168.20.1 | PC2: 192.168.20.10 |
| LAN 3 | 192.168.30.0/24 | Router2: 192.168.30.1 | PC1: 192.168.30.10 |

### Router Backbone Networks

| Link | Suggested Subnet |
|---|---|
| Router0 ↔ Router1 | 10.0.0.0/30 |
| Router0 ↔ Router2 | 10.0.0.4/30 |
| Router1 ↔ Router2 | 10.0.0.8/30 |

Use the appropriate routing method for your lab, such as:

- Static routing
- Dynamic routing such as OSPF or RIP

---

## Configuration Steps

### 1. Place Devices

Add the following devices to the Packet Tracer workspace:

- 3 routers
- 3 switches
- 3 PCs

### 2. Connect Devices

Connect the devices according to the topology diagram:

- PC0 to Switch0
- Switch0 to Router1
- PC2 to Switch2
- Switch2 to Router0
- PC1 to Switch1
- Switch1 to Router2
- Connect Router0, Router1, and Router2 to each other

### 3. Configure Router Hostnames

Example:

```text
Router> enable
Router# configure terminal
Router(config)# hostname Router0
```

Repeat for Router1 and Router2.

### 4. Configure Router Interfaces

Assign IP addresses to the LAN-facing and backbone interfaces.

Example:

```text
Router(config)# interface gigabitEthernet 0/0
Router(config-if)# ip address 192.168.20.1 255.255.255.0
Router(config-if)# no shutdown
```

### 5. Configure PC IP Addresses

Set the IP address, subnet mask, and default gateway for each PC.

Example for PC2:

```text
IP Address: 192.168.20.10
Subnet Mask: 255.255.255.0
Default Gateway: 192.168.20.1
```

### 6. Configure Routing

Configure static routes or a dynamic routing protocol so that each router can reach the remote LAN networks.

### 7. Save the Configuration

```text
Router# copy running-config startup-config
```

---

## Testing and Verification

### Check Router Interfaces

```text
show ip interface brief
```

### Check Routing Table

```text
show ip route
```

### Test LAN-to-LAN Connectivity

From PC0, try to ping PC1 and PC2:

```text
ping 192.168.30.10
ping 192.168.20.10
```

From PC1:

```text
ping 192.168.10.10
ping 192.168.20.10
```

From PC2:

```text
ping 192.168.10.10
ping 192.168.30.10
```

### Troubleshooting Commands

```text
show interfaces
show ip interface
show running-config
```

---

## Expected Result

After correct configuration:

- All router interfaces should be up/up
- Each router should have routes to all LAN networks
- PC0, PC1, and PC2 should be able to ping each other
- Traffic should pass successfully between different LAN segments

---

## Project Structure

```text
network-topology/
├── README.md
├── topology.png
└── network-topology.pkt   # Add your Cisco Packet Tracer file here
```

> The `.pkt` file is not included in this repository. Add your saved Packet Tracer project before sharing the complete project.

---

## Requirements

- Cisco Packet Tracer
- Basic knowledge of IP addressing
- Basic knowledge of router and switch configuration
- Basic understanding of static or dynamic routing

---

## Notes

- Device names in the diagram are Router0, Router1, Router2, Switch0, Switch1, Switch2, PC0, PC1, and PC2.
- The exact meaning of solid and dashed links depends on the Packet Tracer configuration.
- IP addresses and routing protocols should be updated according to your actual lab requirements.
- The topology image is included as `topology.png`.

---

## Future Improvements

- Add VLAN configuration
- Configure DHCP for automatic IP assignment
- Configure a dynamic routing protocol such as OSPF
- Add redundant links for better availability
- Configure SSH access on routers
- Add a simple web or DNS server
- Implement basic network security with ACLs
