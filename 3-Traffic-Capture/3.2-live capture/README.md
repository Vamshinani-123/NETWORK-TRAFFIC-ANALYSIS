# 2.3 Live Traffic Capture Using Wireshark

## 1. Overview

Live traffic capture is the process of collecting network packets in real time from an active network interface.

Wireshark captures packets transmitted and received by the selected interface. These packets can be inspected to understand network communication, protocols and traffic behaviour.

## 2. Objectives

- Understand live network traffic capture.
- Start and stop packet capture using Wireshark.
- Generate normal network activity.
- Observe real-time packets.
- Identify source and destination addresses.
- Save captured traffic for further analysis.

## 3. Requirements

- Windows 10 or Windows 11.
- Wireshark installed.
- Npcap installed and working.
- Active Wi-Fi or Ethernet connection.
- Internet connection for the website test.

## 4. Procedure

### Step 1: Open Wireshark

Launch Wireshark on your computer.

### Step 2: Select Network Interface

Choose the active Wi-Fi or Ethernet interface.

### Step 3: Start Live Capture

Double-click the selected interface or click the Start Capture button.

### Step 4: Generate Network Traffic

Open a web browser and visit:

`https://example.com`

You can also generate DNS traffic using:

`nslookup google.com`

### Step 5: Observe Captured Packets

Return to Wireshark and observe packets appearing in real time.

Check the following fields:

- No.: Packet number.
- Time: Capture timestamp.
- Source: Source address.
- Destination: Destination address.
- Protocol: Identified protocol.
- Length: Packet length in bytes.
- Info: Brief packet description.

### Step 6: Stop Capture

Click the red Stop button in Wireshark.

### Step 7: Save Capture File

1. Select File.
2. Choose Save As.
3. Select the project PCAP folder.
4. Save the capture as:

`live-traffic-capture.pcapng`

## 5. Useful Display Filters

| Filter | Purpose |
|---|---|
| `dns` | Display DNS packets |
| `tcp` | Display TCP traffic |
| `udp` | Display UDP traffic |
| `tls` | Display TLS packets |
| `http` | Display HTTP packets |
| `icmp` | Display ICMP traffic |
| `arp` | Display ARP packets |

## 6. Packet Information to Analyse

During the capture, examine:

- Source and destination IP addresses.
- Source and destination MAC addresses.
- Communication protocols.
- Packet length.
- TCP communication patterns.
- DNS query and response packets.
- TLS handshake activity.

## 7. Expected Observations

A normal browsing session may generate:

- DNS queries and responses.
- TCP connection establishment packets.
- TLS handshake packets.
- Encrypted application data.
- Other supporting network traffic.

Actual packet contents depend on the selected interface, applications and network activity.

## 8. Security Considerations

- Capture only traffic you own or are authorised to monitor.
- Avoid capturing private communications.
- Do not publish sensitive PCAP data on public repositories.
- Review capture files before uploading them to GitHub.

## 9. Learning Outcomes

After completing this practical, the learner should be able to:

- Start and stop live packet capture.
- Identify network communication in real time.
- Recognise common network protocols.
- Save PCAPNG files for further investigation.
- Understand the basics of packet-level analysis.

## 10. Conclusion

Live traffic capture is a fundamental skill in network analysis and cybersecurity. Wireshark provides visibility into real-time network communication and helps investigate network behaviour, troubleshoot connectivity and support security monitoring.

---

**Category:** Wireshark Traffic Capture  
**Topic:** 2.3 – Live Traffic Capture  
**Documentation Type:** Practical Lab  
**Status:** Practical verification pending.