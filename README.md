# RIP Routing with Three Routers using Cisco Packet Tracer

## Overview

This project demonstrates the implementation of **Routing Information Protocol (RIP)** in a network consisting of three interconnected routers. RIP is a dynamic routing protocol that automatically exchanges routing information between routers, allowing them to discover and maintain routes without manually configuring each destination network.

This lab illustrates how routers learn routes dynamically and establish communication between multiple LANs.

---

##  Objectives

- Design a network with three interconnected routers.
- Configure IP addresses for routers and end devices.
- Configure serial interfaces between routers.
- Configure RIP on all routers.
- Enable automatic route exchange between routers.
- Verify end-to-end connectivity using ping.

---

##  Software Used

- Cisco Packet Tracer

---

##  Network Topology

### Devices Used

- 3 Cisco Routers
- 3 Switches
- Multiple PCs
- Serial (DCE/DTE) Connections
- Copper Straight-Through Cables

Each router is connected to:
- One Local Area Network (LAN)
- Neighboring routers via serial links

---

##  Network Addressing

### LAN Networks

| Network | Connected Router |
|---------|------------------|
| 192.168.1.0/24 | Router 3 |
| 192.168.2.0/24 | Router 6 |
| 192.168.3.0/24 | Router 5 |

### Serial Network

| Connection | Example IP Addresses |
|------------|----------------------|
| Router3 ↔ Router6 | 11.0.0.1 / 11.0.0.2 |

---

##  Configuration Performed

- Configured FastEthernet interfaces.
- Assigned IP addresses to all PCs.
- Configured serial interfaces between routers.
- Enabled interfaces using `no shutdown`.
- Configured clock rate on DCE serial interfaces.
- Enabled RIP routing on all routers.
- Advertised LAN and serial networks using RIP.
- Verified routing information exchange.

---

##  Key Commands Used

### Configure Router Interface

```bash
interface fastEthernet 0/0
ip address <IP_Address> <Subnet_Mask>
no shutdown
```

### Configure Serial Interface

```bash
interface serial 0/0/0
ip address <IP_Address> <Subnet_Mask>
clock rate 64000
no shutdown
```

### Configure RIP

```bash
router rip
version 2
no auto-summary
network 11.0.0.0
network 192.168.1.0
```

> Similar RIP configuration was performed on the remaining routers using their respective LAN networks.

### Verify Routing Table

```bash
show ip route
```

### Verify RIP Configuration

```bash
show ip protocols
```

---

## Verification

After configuring RIP:

- Routers dynamically learned remote networks.
- Routing tables were automatically updated.
- PCs on different LANs successfully communicated using **ping**.
- End-to-end connectivity across all networks was established.

---

##  Concepts Learned

- Dynamic Routing
- Routing Information Protocol (RIP)
- RIP Version 2
- Router Configuration
- Serial Communication
- Route Advertisement
- Routing Tables
- IP Addressing
- Network Troubleshooting

---

## Repository Contents

- `RIP-3-Routers.pkt` – Cisco Packet Tracer simulation
- `README.md` – Project documentation

---

##  Future Improvements

- Compare RIP with Static Routing.
- Implement OSPF and EIGRP.
- Add redundant links and observe route convergence.
- Configure route summarization and authentication.

---
