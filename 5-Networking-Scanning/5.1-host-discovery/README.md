# 5.1 Host Discovery Using Nmap

## 1. Overview

Host Discovery is a network scanning technique used to identify active devices within a network. It helps security analysts discover reachable hosts and understand network activity.

## 2. Objectives

- Identify active devices in a network.
- Discover reachable IP addresses.
- Understand host discovery techniques.
- Capture network discovery traffic using Wireshark.

## 3. Tools Used

- Kali Linux
- Windows 10
- Nmap
- Wireshark

## 4. Practical Implementation
![alt text](image.png)
### Step 1: Identify Network Configuration

Kali Linux:

`ip addr`

Windows PowerShell:

`ipconfig`

Identify the network subnet.

### Step 2: Perform Host Discovery

Execute in Kali Linux:

`sudo nmap -sn 192.168.56.0/24`

Replace the example subnet with your actual lab subnet.

### Step 3: Perform ARP-Based Discovery

`sudo nmap -sn -PR 192.168.56.0/24`

This uses ARP requests to discover devices on the local network.

### Step 4: Capture Discovery Traffic

1. Open Wireshark.
2. Select the active network interface.
3. Start packet capture.
4. Execute the Nmap discovery command.
5. Observe ARP and ICMP packets.

### Step 5: Apply Wireshark Filters

| Filter | Purpose |
|---|---|
| `arp` | Display ARP packets |
| `icmp` | Display ICMP packets |
| `arp.opcode == 1` | ARP Requests |
| `arp.opcode == 2` | ARP Replies |
| `icmp.type == 8` | Echo Requests |
| `icmp.type == 0` | Echo Replies |

### Step 6: Analyse Results

Examine:

- Discovered IP addresses.
- Reachable devices.
- MAC addresses, where available.
- ARP requests and responses.
- ICMP responses.

## 5. Key Learning Outcomes

- Discovered active hosts using Nmap.
- Identified reachable network devices.
- Captured ARP and ICMP packets.
- Analysed network discovery traffic using Wireshark.

## 6. Conclusion

Successfully performed host discovery using Nmap and Wireshark. Identified reachable devices and examined network discovery packets to understand network reconnaissance techniques.

---

**Category:** Networking Scanning  
**Topic:** 5.1 – Host Discovery  
**Documentation Type:** Practical  
**Status:** Completed