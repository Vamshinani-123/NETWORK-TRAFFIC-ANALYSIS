# 1.4 MAC Addressing

## 1. Overview

A Media Access Control (MAC) address is a hardware-level identifier associated with a network interface. It is used for communication within a local network at the Data Link layer of the OSI model.

A MAC address helps identify network interfaces during Ethernet and Wi-Fi communication.

## 2. Objectives

- Understand the purpose of MAC addressing.
- Learn the structure of a MAC address.
- Identify different MAC address types.
- Understand the relationship between MAC and IP addresses.
- Learn how to view MAC addresses on Windows and Linux.
- Understand MAC addressing in network packet analysis.

## 3. MAC Address Structure

A traditional MAC-48 address contains 48 bits (6 bytes), commonly represented as six hexadecimal pairs.

Example:

`00:1A:2B:3C:4D:5E`

Other common representations include:

- `00-1A-2B-3C-4D-5E`
- `001A.2B3C.4D5E`

The first 24 bits commonly identify the assigned manufacturer prefix (OUI), while the remaining bits identify the interface within that allocation.

## 4. Types of MAC Addresses

### 4.1 Unicast MAC Address
Identifies a single network interface for one-to-one communication.

### 4.2 Multicast MAC Address
Identifies a group of network interfaces for group communication.

### 4.3 Broadcast MAC Address
Used to reach all devices on an Ethernet broadcast domain.

Example:

`FF:FF:FF:FF:FF:FF`

## 5. MAC Address vs IP Address

| Feature | MAC Address | IP Address |
|---|---|---|
| Purpose | Local interface identification | Logical network addressing |
| OSI association | Data Link layer | Network layer |
| Address type | Hardware/interface identifier | Logical address |
| Format | Hexadecimal | IPv4 decimal or IPv6 hexadecimal |
| Example | 00:1A:2B:3C:4D:5E | 192.168.1.10 |

## 6. Useful Commands

### Windows

Display network configuration:

`ipconfig /all`

Find the Physical Address field to view the MAC address.

### Linux / Kali Linux

Display network interfaces:

`ip link show`

Display detailed interface information:

`ip addr show`

## 7. Practical Relevance to Wireshark

Wireshark displays source and destination MAC addresses in Ethernet frames.

Useful display filters:

- `eth` – Display Ethernet packets.
- `eth.src == 00:1A:2B:3C:4D:5E` – Filter by source MAC.
- `eth.dst == 00:1A:2B:3C:4D:5E` – Filter by destination MAC.
- `eth.addr == 00:1A:2B:3C:4D:5E` – Filter by either address.

Replace the example MAC address with an address from your own capture.

## 8. Key Learning Outcomes

- Understand MAC address structure.
- Identify unicast, multicast and broadcast addresses.
- Differentiate MAC addresses from IP addresses.
- View MAC addresses using Windows and Linux commands.
- Inspect Ethernet source and destination addresses in Wireshark.

## 9. Conclusion

MAC addressing is an essential component of local network communication. Understanding MAC addresses helps with Ethernet frame analysis, network troubleshooting and cybersecurity investigations.

---

**Category:** Networking Fundamentals  
**Topic:** 1.4 – MAC Addressing  
**Documentation Type:** Technical Theory  
**Status:** Completed