# 4.5 ICMP Traffic Analysis

## 1. Overview

Internet Control Message Protocol (ICMP) is a network-layer protocol used for error reporting, diagnostics and network troubleshooting. It is commonly used by tools such as ping to test connectivity between network devices.

## 2. Objectives

- Understand ICMP communication.
- Capture ICMP packets using Wireshark.
- Identify Echo Request and Echo Reply messages.
- Analyse ICMP message types and codes.
- Investigate network connectivity and error messages.

## 3. Tools Used

- Kali Linux
- Windows 10
- Wireshark
- Ping Command

## 4. Practical Implementation

### Step 1: Generate ICMP Traffic

Open the Kali Linux terminal and execute:

`ping -c 4 8.8.8.8`

To test communication with Windows 10, execute:

`ping -c 4 <Windows-IP>`

Replace the example with your actual Windows IP address.

### Step 2: Capture ICMP Packets

1. Open Wireshark.
2. Select the active network interface.
3. Start packet capture.
4. Execute the ping commands.
5. Observe the generated ICMP packets.
![alt text](image.png)

### Step 3: Apply Wireshark Filters

| Display Filter | Purpose |
|---|---|
| `icmp` | Display ICMP packets |
| `icmp.type == 8` | Echo Request |
| `icmp.type == 0` | Echo Reply |
| `icmp.type == 3` | Destination Unreachable |
| `icmp.type == 11` | Time Exceeded |

### Step 4: Analyse ICMP Packets

Inspect the following fields:

- Source IP address
- Destination IP address
- ICMP message type
- ICMP code
- Checksum
- Identifier
- Sequence number
- Response time

### Step 5: Investigate ICMP Traffic

Examine Echo Request and Echo Reply packets to verify connectivity. Investigate Destination Unreachable and Time Exceeded messages to identify possible network communication issues.

## 5. Key Learning Outcomes

- Generated ICMP traffic using ping.
- Captured ICMP packets using Wireshark.
- Identified Echo Request and Echo Reply messages.
- Analysed ICMP types and codes.
- Understood ICMP-based network troubleshooting.

## 6. Conclusion

Successfully performed ICMP traffic analysis using Wireshark. Captured and examined ICMP packets to understand network diagnostics, connectivity testing and error reporting.

---

**Category:** Protocol Analysis  
**Topic:** 4.5 – ICMP Traffic Analysis  
**Documentation Type:** Practical  
**Status:** Completed