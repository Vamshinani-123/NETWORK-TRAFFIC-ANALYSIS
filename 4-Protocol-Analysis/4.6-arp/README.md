# 4.6 ARP Traffic Analysis

## 1. Overview

Address Resolution Protocol (ARP) is used to map an IPv4 address to its corresponding MAC address within a local network. It enables devices to identify the destination hardware address required for Ethernet communication.

## 2. Objectives

- Understand ARP functionality.
- Capture ARP packets using Wireshark.
- Identify ARP Request and Reply messages.
- Analyse IP-to-MAC address mapping.
- Understand ARP communication within a LAN.
- Identify potential ARP spoofing indicators.

## 3. Tools Used

- Kali Linux
- Windows 10
- Wireshark
- ARP Command

## 4. Practical Implementation

### Step 1: View ARP Cache

In Kali Linux, execute:

`ip neigh show`

In Windows PowerShell, execute:

`arp -a`

Observe the IP addresses and their associated MAC addresses.

### Step 2: Generate ARP Traffic

In Kali Linux, execute:

`sudo ip neigh flush all`

Then generate network communication:

`ping -c 4 <Windows-IP>`

Replace the example with your actual Windows IP address.

This can trigger ARP resolution if the destination is on the same local network and its MAC address is not already cached.

### Step 3: Capture ARP Packets

1. Open Wireshark.
2. Select the active network interface.
3. Start packet capture.
4. Generate ARP traffic using the commands above.
5. Observe ARP Request and Reply packets.

### Step 4: Apply Wireshark Filters

| Display Filter | Purpose |
|---|---|
| `arp` | Display ARP packets |
| `arp.opcode == 1` | ARP Request |
| `arp.opcode == 2` | ARP Reply |
| `arp.src.proto_ipv4` | Filter by sender IPv4 address |
| `arp.dst.proto_ipv4` | Filter by target IPv4 address |

### Step 5: Analyse ARP Packets

Inspect the following fields:

- Sender MAC address
- Sender IP address
- Target MAC address
- Target IP address
- ARP operation code
- Ethernet source address
- Ethernet destination address

### Step 6: Investigate ARP Traffic
![alt text](image.png)

Observe ARP requests and replies to understand IP-to-MAC address resolution. Look for unexpected or conflicting IP-to-MAC mappings that may require further investigation for possible ARP spoofing.

## 5. Key Learning Outcomes

- Examined ARP cache entries.
- Generated ARP traffic.
- Captured ARP packets using Wireshark.
- Identified ARP Request and Reply messages.
- Analysed IP-to-MAC address mapping.
- Understood basic ARP spoofing investigation indicators.

## 6. Conclusion

Successfully performed ARP traffic analysis using Wireshark. Captured and examined ARP packets to understand address resolution and local network communication.

---

**Category:** Protocol Analysis  
**Topic:** 4.6 – ARP Traffic Analysis  
**Documentation Type:** Practical  
**Status:** Completed