# AESHA-CHAUDHARY-DCN-LAB-EXPERIMENT-FILE-590025445
#  Data Communication and Networks (DCN) Lab

## About This Repository

This repository contains the practical work and experiments performed as part of the **Data Communication and Networks (DCN) Lab**.

The experiments cover fundamental concepts of computer networking, network configuration, error detection and correction, IP addressing, routing, network simulation, packet analysis, and network scanning.

The practical implementations use tools such as **Cisco Packet Tracer, Wireshark, and Nmap**, along with programming-based implementations of important networking algorithms.

---

##  Student Details

**Name:** Aesha Chaudhary  
**SAP ID:** 590025445  
**Batch:** 1  
**Course:** Data Communication and Networks  
**University:** UPES  

---

##  Objectives

The main objectives of this lab are:

- Understand basic networking devices and their functions.
- Learn different network topologies.
- Understand framing and error-control techniques.
- Implement Bit Stuffing and De-stuffing.
- Implement CRC and Hamming Code.
- Configure switches, routers, and end devices.
- Understand IPv4 addressing, subnetting, and supernetting.
- Configure communication between multiple networks.
- Verify network connectivity using commands such as `ping`.
- Analyze network packets using Wireshark.
- Perform network discovery and port scanning using Nmap.

---

##  Experiments

| No. | Experiment | Major Concepts / Tools |
|---|---|---|
| **1** | Familiarization with Networking Devices | Hub, Switch, Router, Modem, Bridge, Repeater, Access Point |
| **2** | Bit Stuffing and De-stuffing | Data Link Layer, Framing |
| **3** | CRC and Hamming Code | Error Detection & Error Correction |
| **4** | Basic Networking and Device Configuration Commands | Cisco Packet Tracer, Switch/Router CLI |
| **5** | Basic Switch and End Device Configuration | IP Configuration, VLAN, Ping |
| **6** | Network Topologies | Star, Bus, Ring, Mesh |
| **7** | Network IP, Subnetting and Supernetting | IPv4, CIDR, Subnet Mask, Address Calculation |
| **8** | Network Topology Using Two and More Than Two Routers | Routing, Multi-Router Communication |
| **9** | Router-Based Network Configuration | RIP, Routing Tables, Packet Tracer |
| **10** | Wireshark and Nmap | Packet Analysis, Network Scanning & Discovery |

---

##  Tools & Technologies

###  Cisco Packet Tracer
Used for designing, configuring, simulating, and testing computer networks.

###  Wireshark
Used for capturing and analyzing network packets and protocols such as:

- TCP
- UDP
- HTTP/HTTPS
- DNS
- ICMP
- ARP

###  Nmap
Used for network discovery and scanning, including:

- Host discovery
- Port scanning
- Service detection
- Network inventory
- Security auditing

###  Programming
Programs are implemented for concepts such as:

- Bit Stuffing
- Bit De-stuffing
- Cyclic Redundancy Check (CRC)
- Hamming Code

---

##  Networking Concepts Covered

The repository demonstrates practical understanding of:

`Networking Devices` • `OSI Model` • `Ethernet` • `IEEE 802.3` • `IPv4` • `Subnetting` • `Supernetting` • `CIDR` • `VLAN` • `Routing` • `RIP` • `Network Topologies` • `CRC` • `Hamming Code` • `Bit Stuffing` • `Packet Analysis` • `Port Scanning`

---

##  Networking Devices Studied

The experiments include the study of:

- **Hub** — Connects devices and broadcasts data to all connected ports.
- **Switch** — Uses MAC addresses to forward frames to the appropriate device.
- **Router** — Uses IP addresses to connect different networks.
- **Modem** — Connects a network to an Internet service through signal conversion.
- **Bridge** — Connects and filters traffic between LAN segments.
- **Repeater** — Regenerates weak signals to extend transmission distance.
- **Access Point** — Provides wireless devices access to a network.

---

##  Error Detection & Correction

### CRC — Cyclic Redundancy Check

CRC is used for **error detection** during data transmission. It uses polynomial division to generate CRC bits that are appended to the transmitted data.

### Hamming Code

Hamming Code provides **error detection and correction** by adding parity bits at specific positions. The implementation demonstrates detection and correction of a **single-bit error**.

---

##  Network Topologies

The following network topologies are created and tested using Cisco Packet Tracer:

###  Star Topology
All devices connect to a central networking device.

###  Bus Topology
Devices communicate through a common communication path.

###  Ring Topology
Devices are connected in a ring-like structure.

###  Mesh Topology
Devices have multiple interconnected communication paths.

Connectivity between devices is verified using **ping tests**.

---

##  IP Addressing, Subnetting & Supernetting

The lab includes practical understanding of:

- IPv4 address structure
- Class A, B, C, D and E addresses
- Network ID and Host ID
- Subnet masks
- CIDR notation
- Subnet calculation
- Valid host ranges
- Network addresses
- Broadcast addresses
- Supernetting
- Route aggregation

---

## Cisco CLI Commands

Some important Cisco commands practiced during the experiments include:

```bash
enable
configure terminal
hostname <name>
enable secret <password>
line console 0
line vty 0 4
interface vlan 1
ip address <IP> <subnet-mask>
no shutdown
show running-config
show ip interface brief
copy running-config startup-config
ping <IP-address>
```

These commands are used for device configuration, security, IP assignment, interface management, configuration verification, and connectivity testing.

---

##  Wireshark vs Nmap

| Feature | Wireshark | Nmap |
|---|---|---|
| Type | Packet Analyzer | Network Scanner |
| Main Work | Captures and analyzes traffic | Scans hosts and ports |
| Analysis | Individual packets | Devices, ports and services |
| Main Purpose | Traffic & protocol analysis | Network discovery |
| Example | Analyze TCP packets | Find open port 80 |

**Easy way to remember:**

>  **Wireshark = Capture + Analyze Packets**  
>  **Nmap = Scan + Discover Hosts, Ports & Services**

---

##  Learning Outcomes

After completing these experiments, I gained practical experience in:

- Understanding networking devices and communication media.
- Designing network topologies.
- Configuring switches, routers, VLANs, and end devices.
- Applying IP addressing and subnetting concepts.
- Configuring routing between different networks.
- Testing network connectivity.
- Implementing error detection and correction techniques.
- Capturing and analyzing network packets.
- Performing basic network scanning and discovery.
- Using Cisco networking commands in simulated environments.

---

##  Repository Purpose

This repository serves as a complete record of my **DCN laboratory work** and demonstrates both theoretical understanding and practical implementation of fundamental computer networking concepts.

---

##  Author

**Aesha Chaudhary**  
SAP ID: **590025445**  
Batch: **1**  
**UPES**

---

 **If you find this repository useful, feel free to star it!**

### Data Communication and Networks | Cisco Packet Tracer | Wireshark | Nmap
