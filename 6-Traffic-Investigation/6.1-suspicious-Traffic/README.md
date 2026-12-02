# 6.1 Suspicious Traffic Analysis Using Wireshark

## 1. Overview

Suspicious Traffic Analysis involves monitoring and examining network packets to identify unusual communication patterns that may indicate malicious activity, unauthorized access or potential security threats.

## 2. Objectives

- Identify unusual network traffic.
- Monitor unexpected IP addresses and ports.
- Detect repeated connection attempts.
- Analyse suspicious packet patterns.
- Investigate potential network security threats using Wireshark.

## 3. Tools Used

- Kali Linux
- Windows 10
- Wireshark
- Nmap

## 4. Practical Implementation

### Step 1: Start Packet Capture

1. Open Wireshark.
2. Select the active network interface.
3. Start packet capture.
4. Generate normal network traffic using browsing and ping commands.

### Step 2: Generate Network Activity

In Kali Linux, execute:

`ping -c 10 8.8.8.8`

Perform a network scan against your authorized lab network:

`sudo nmap -sS <Target-IP>`

### Step 3: Apply Wireshark Filters

| Display Filter | Purpose |
|---|---|
| `tcp.flags.syn == 1 && tcp.flags.ack == 0` | Identify initial TCP connection attempts |
| `tcp.flags.reset == 1` | Identify TCP reset packets |
| `icmp` | Display ICMP traffic |
| `dns` | Investigate DNS requests |
| `arp` | Examine ARP communication |
| `tcp.analysis.retransmission` | Identify TCP retransmissions |
| `ip.addr == <Target-IP>` | Filter traffic involving a target |

### Step 4: Investigate Suspicious Traffic

Examine the following indicators:

- Repeated connection attempts.
- Unexpected external IP addresses.
- Unusual destination ports.
- Excessive DNS requests.
- Repeated TCP SYN packets.
- Unusual ARP responses.
- Abnormally high packet retransmissions.

### Step 5: Analyse Captured Packets
![alt text](image.png)

Inspect:

- Source IP address.
- Destination IP address.
- Source and destination ports.
- Protocol type.
- Packet frequency.
- TCP flags.
- DNS query names.
- Packet timestamps.

### Step 6: Document Investigation Findings

Record the suspicious communication patterns, affected IP addresses, protocols and packet details.

Compare observations against normal lab traffic before identifying any activity as potentially malicious.

## 5. Key Learning Outcomes

- Captured and examined network traffic.
- Identified unusual communication patterns.
- Applied Wireshark investigation filters.
- Analysed TCP, DNS, ICMP and ARP packets.
- Understood basic network threat investigation.

## 6. Conclusion

Successfully performed suspicious traffic analysis using Wireshark. Examined network packets and communication patterns to understand potential security indicators and practical network investigation techniques.

---

**Category:** Traffic Investigation  
**Topic:** 6.1 – Suspicious Traffic Analysis  
**Documentation Type:** Practical  
**Status:** Completed