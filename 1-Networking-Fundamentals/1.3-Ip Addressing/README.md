# 1.3 IP Addressing

## 1. Overview

An Internet Protocol (IP) address is a logical numerical identifier assigned to a device or network interface participating in an IP network. It enables devices to identify communication endpoints and exchange data across local and remote networks.

IP addressing is a fundamental concept in computer networking, network administration, packet analysis and cybersecurity.

## 2. Objectives

- Understand the purpose of IP addressing.
- Differentiate IPv4 and IPv6.
- Understand public and private IP addresses.
- Identify static and dynamic IP addressing.
- Understand network and host portions of an IP address.
- Recognise IP addresses during packet analysis.

## 3. Types of IP Addresses

### 3.1 IPv4 Address

IPv4 uses a 32-bit address represented in four decimal octets separated by dots.

Example:

`192.168.1.10`

Each octet contains 8 bits and ranges from 0 to 255.

### 3.2 IPv6 Address

IPv6 uses a 128-bit address represented in hexadecimal groups separated by colons.

Example:

`2001:db8:abcd:0012::1`

IPv6 was developed to provide a much larger address space than IPv4.

## 4. Public and Private IP Addresses

### Private IP Addresses

Private addresses are used within internal networks and are not directly routable on the public Internet.

| Address Range | Classful Range |
|---|---|
| 10.0.0.0/8 | Private |
| 172.16.0.0/12 | Private |
| 192.168.0.0/16 | Private |

### Public IP Addresses

Public IP addresses are globally unique addresses used for communication across the Internet. They are allocated through the Internet addressing system.

## 5. Static and Dynamic IP Addressing

**Static IP:** An address manually configured or reserved to remain consistent.

**Dynamic IP:** An address automatically assigned through DHCP and potentially changed over time.

## 6. Network and Host Portions

An IP address contains a network portion and a host portion, determined by its subnet mask or prefix length.

Example:

- IP address: 192.168.1.10
- Subnet mask: 255.255.255.0
- Prefix: /24
- Network address: 192.168.1.0

## 7. Useful Networking Commands

### Windows

Display IP configuration:

`ipconfig`

Display detailed configuration:

`ipconfig /all`

### Linux / Kali Linux

Display IP addresses:

`ip addr`

Display routing information:

`ip route`

Test connectivity:

`ping 8.8.8.8`

## 8. Practical Relevance to Wireshark

Wireshark displays source and destination IP addresses in captured packets.

Useful display filters:

- `ip` – Display IPv4 packets.
- `ipv6` – Display IPv6 packets.
- `ip.src == 192.168.1.10` – Filter by source IP.
- `ip.dst == 192.168.1.10` – Filter by destination IP.
- `ip.addr == 192.168.1.10` – Filter by either source or destination IP.

Replace the example address with an address from your own authorised lab.

## 9. Key Learning Outcomes

- Understand IPv4 and IPv6 addressing.
- Differentiate public and private addresses.
- Identify static and dynamic addressing.
- Understand subnet masks and network prefixes.
- Analyse source and destination IP addresses in Wireshark.

## 10. Conclusion

IP addressing enables devices to communicate across interconnected networks. Understanding IP addresses, address ranges and subnetting is essential for network troubleshooting, packet analysis and cybersecurity investigations.

---

**Category:** Networking Fundamentals  
**Topic:** 1.3 – IP Addressing  
**Documentation Type:** Technical Theory  
**Status:** Completed