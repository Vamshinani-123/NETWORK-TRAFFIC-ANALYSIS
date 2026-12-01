# 1.5 Network Devices

## 1. Overview

Network devices are hardware components used to connect computers, servers and other devices within a network. They enable data transmission, communication, routing, switching, security and network management.

Understanding network devices is essential for network administration, troubleshooting and cybersecurity.

## 2. Objectives

- Understand the purpose of common network devices.
- Identify the functions of routers, switches and hubs.
- Understand the roles of modems, access points and firewalls.
- Learn how network devices support communication.
- Identify network devices during troubleshooting and security investigations.

## 3. Types of Network Devices

### 3.1 Router

A router connects different IP networks and forwards packets based on routing information.

Functions:
- Connects separate networks.
- Selects packet forwarding paths.
- Maintains routing information.
- Supports communication between local networks and the Internet.

### 3.2 Switch

A network switch connects devices within a local area network (LAN).

Functions:
- Forwards Ethernet frames.
- Learns MAC addresses.
- Maintains a MAC address table.
- Reduces unnecessary traffic compared with a traditional hub.

### 3.3 Hub

A hub connects multiple Ethernet devices and repeats incoming signals to all other ports.

Characteristics:
- Operates at the Physical layer.
- Does not learn MAC addresses.
- Shares bandwidth among connected devices.
- Is largely obsolete in modern networks.

### 3.4 Modem

A modem converts signals to enable communication over an Internet service provider's transmission medium.

Functions:
- Connects a customer network to an ISP.
- Supports the technology used by the Internet connection.
- May be integrated with a router.

### 3.5 Firewall

A firewall monitors and controls network traffic according to configured security rules.

Functions:
- Filters incoming and outgoing traffic.
- Restricts unauthorised connections.
- Enforces network access policies.
- Helps protect network resources.

### 3.6 Wireless Access Point (WAP)

A wireless access point allows Wi-Fi devices to connect to a wired network.

Functions:
- Provides wireless connectivity.
- Connects wireless clients to a LAN.
- Supports wireless authentication and encryption.

### 3.7 Network Interface Card (NIC)

A Network Interface Card provides a device with a wired or wireless network connection.

Functions:
- Sends and receives network frames.
- Provides a network interface.
- Has a MAC address associated with its interface.

### 3.8 Repeater

A repeater regenerates or retransmits signals to extend the reach of a network connection.

### 3.9 Bridge

A bridge connects LAN segments and forwards frames based on MAC addresses.

## 4. Comparison of Network Devices

| Device | Primary Function | OSI Association |
|---|---|---|
| Hub | Repeats signals | Layer 1 |
| Repeater | Regenerates signals | Layer 1 |
| Switch | Forwards frames using MAC addresses | Layer 2 |
| Bridge | Connects LAN segments | Layer 2 |
| Router | Routes IP packets | Layer 3 |
| Firewall | Filters network traffic | Depends on implementation |
| Access Point | Provides wireless LAN connectivity | Mainly Layers 1 and 2 |
| NIC | Provides network connectivity | Layers 1 and 2 |

## 5. Practical Relevance to Network Analysis

Network devices play an important role in understanding captured network traffic.

Examples:
- Routers forward packets between networks.
- Switches forward frames within a LAN.
- Firewalls allow or block traffic based on rules.
- Access points connect wireless clients.
- NICs send and receive captured network frames.

## 6. Useful Commands

### Windows

Display network configuration:

`ipconfig /all`

Display routing table:

`route print`

Display ARP cache:

`arp -a`

### Linux / Kali Linux

Display network interfaces:

`ip link show`

Display routing table:

`ip route`

Display neighbour table:

`ip neigh`

## 7. Key Learning Outcomes

- Identify common network devices.
- Understand their functions and differences.
- Recognise their roles in network communication.
- Understand how network devices affect traffic flow.
- Use basic commands to inspect network configuration.

## 8. Conclusion

Network devices provide the infrastructure required for communication between systems. Understanding their functions is important for network troubleshooting, network security monitoring and cybersecurity investigations.

---

**Category:** Networking Fundamentals  
**Topic:** 1.5 – Network Devices  
**Documentation Type:** Technical Theory  
**Status:** Completed