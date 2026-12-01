# 1.4 MAC Addressing

## 1. Overview

A Media Access Control (MAC) address is a hardware-level identifier associated with a network interface. It is primarily used for communication between devices within a local area network (LAN).

MAC addressing operates at **Layer 2 – Data Link Layer** of the OSI model.

## 2. Objectives

- Understand the purpose of MAC addresses.
- Learn the structure and format of a MAC address.
- Identify different types of MAC addresses.
- Understand the difference between MAC and IP addresses.
- Learn how to identify MAC addresses using system commands.
- Understand how MAC addresses appear in Wireshark.

## 3. MAC Address Structure

A standard MAC-48 address contains 48 bits (6 bytes).

Example:

`00:1A:2B:3C:4D:5E`

Common formats:

- `00:1A:2B:3C:4D:5E`
- `00-1A-2B-3C-4D-5E`
- `001A.2B3C.4D5E`

### MAC Address Components

A traditional universally administered MAC address is divided into:

- **First 24 bits:** Organizationally Unique Identifier (OUI), generally identifying the organisation to which the address block was assigned.
- **Last 24 bits:** Interface-specific portion assigned within that block.

Note: MAC addresses can also be locally administered or randomized.

## 4. Types of MAC Addresses

### 4.1 Unicast MAC Address

Identifies a single network interface for one-to-one communication.

### 4.2 Multicast MAC Address

Identifies a group of interfaces for one-to-many communication.

### 4.3 Broadcast MAC Address

Used to send an Ethernet frame to all devices on the local broadcast domain.

Broadcast MAC address:

`FF:FF:FF:FF:FF:FF`

## 5. MAC Address vs IP Address

| Feature | MAC Address | IP Address |
|---|---|---|
| Purpose | Local network frame delivery | Logical network addressing |
| OSI Layer | Layer 2 | Layer 3 |
| Format | 48-bit MAC-48 | IPv4: 32-bit; IPv6: 128-bit |
| Assignment | Factory-assigned or locally administered | Static or dynamically assigned |
| Example | 00:1A:2B:3C:4D:5E | 192.168.1.10 |

## 6. Practical Commands

### Windows

Display network configuration and MAC addresses:

`ipconfig /all`

Look for the **Physical Address** field.

Display the ARP cache:

`arp -a`

### Linux / Kali Linux

Display network interfaces:

`ip link show`

Display interface addresses:

`ip addr show`

Display the neighbour table:

`ip neigh`

## 7. MAC Address Analysis Using Wireshark

Wireshark can be used to inspect source and destination MAC addresses in Ethernet frames.

### Useful Display Filters

| Filter | Purpose |
|---|---|
| `eth` | Display Ethernet frames |
| `eth.src == 00:1A:2B:3C:4D:5E` | Filter by source MAC |
| `eth.dst == 00:1A:2B:3C:4D:5E` | Filter by destination MAC |
| `eth.addr == 00:1A:2B:3C:4D:5E` | Match either address |

Replace the example MAC address with an address from your own authorised lab capture.

### Fields to Observe

- Source MAC Address
- Destination MAC Address
- Ethernet Type
- Frame Length

## 8. Cybersecurity Relevance

MAC addressing is useful in network security investigations.

Examples:

- Identifying devices communicating on a LAN.
- Investigating unexpected network interfaces.
- Understanding ARP-related network activity.
- Analysing MAC address spoofing.
- Reviewing network access-control configurations.

**Important:** A MAC address is not a reliable identity or authentication mechanism because it can be changed or spoofed.

## 9. Key Learning Outcomes

- Understand the structure of MAC addresses.
- Differentiate unicast, multicast and broadcast addresses.
- Compare MAC addressing with IP addressing.
- Identify MAC addresses using Windows and Linux commands.
- Inspect Ethernet addresses in Wireshark.

## 10. Conclusion

MAC addressing is an essential part of local network communication. Understanding MAC addresses helps cybersecurity learners analyse Ethernet frames, investigate network activity and understand device communication within a LAN.

---

**Category:** Networking Fundamentals  
**Topic:** 1.4 – MAC Addressing  
**Documentation Type:** Technical Theory  
**Status:** Completed