# 5.1 Host Discovery Using Nmap

## 1. Overview

Host Discovery is a network scanning technique used to identify active devices within a network. It helps network administrators and security analysts discover reachable hosts and understand network activity.

## 2. Objectives

- Identify active devices in a network.
- Discover IP addresses of reachable hosts.
- Understand host discovery techniques.
- Perform network discovery using Nmap.
- Analyse network responses using Wireshark.

## 3. Tools Used

- Kali Linux
- Windows 10
- Nmap
- Wireshark

## 4. Practical Implementation

### Step 1: Identify Network Configuration

In Kali Linux, execute:

`ip addr`

In Windows PowerShell, execute:

`ipconfig`

Identify the IP address and subnet of the systems.

### Step 2: Discover Active Hosts

Execute the following command in Kali Linux:

`sudo nmap -sn 192.168.56.0/24`

Replace the example subnet with your actual network subnet.

This performs host discovery without a port scan.

### Step 3: Perform ARP-Based Discovery

For a local Ethernet network, execute:

`sudo nmap -sn -PR 192.168.56.0/24`

This uses ARP requests to discover local network hosts.

### Step 4: Capture Discovery Traffic

1. Open Wireshark.
2. Select the active network interface.
3. Start packet capture.
4. Execute the Nmap discovery command.
5. Observe ARP, ICMP and other discovery packets.

### Step 5: Apply Wireshark Filters

| Display Filter | Purpose |
|---|---|
| `arp` | Display ARP traffic |
| `icmp` | Display ICMP traffic |
| `icmp.type == 8` | ICMP Echo Requests |
| `icmp.type == 0` | ICMP Echo Replies |
| `arp.opcode == 1` | ARP Requests |
| `arp.opcode == 2` | ARP Replies |

### Step 6: Analyse Results
![alt text](image-1.png)

Examine:

- Discovered IP addresses.
- Active and reachable hosts.
- MAC addresses, when available.
- Host discovery responses.
- Network interface activity.

## 5. Key Learning Outcomes

- Identified network configuration and subnet information.
- Discovered active hosts using Nmap.
- Performed ARP-based network discovery.
- Captured discovery packets using Wireshark.
- Analysed ARP and ICMP communication.

## 6. Conclusion

Successfully performed host discovery using Nmap and Wireshark. Identified reachable network devices and analysed discovery traffic to understand network visibility and basic network reconnaissance.

---

**Category:** Networking Scanning  
**Topic:** 5.1 – Host Discovery  
**Documentation Type:** Practical  
**Status:** Completed