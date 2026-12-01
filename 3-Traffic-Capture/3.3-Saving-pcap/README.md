# 2.4 Saving PCAP Files Using Wireshark

## 1. Overview

Wireshark allows users to save captured network traffic into files for later inspection and analysis.

Packet capture files preserve network packet information, including protocol details, timestamps, source addresses and destination addresses.

Common capture file formats include PCAP and PCAPNG.

## 2. Objectives

- Understand packet capture file formats.
- Learn how to save network traffic in Wireshark.
- Understand the difference between PCAP and PCAPNG.
- Open previously saved capture files.
- Organise capture files for cybersecurity investigations.

## 3. Capture File Formats

### 3.1 PCAP

PCAP is a widely supported packet capture file format.

Characteristics:
- Stores captured network packets.
- Supported by many packet analysis tools.
- Useful for sharing and analysing packet captures.

File extension: `.pcap`

### 3.2 PCAPNG

PCAP Next Generation (PCAPNG) is a more flexible packet capture format.

Characteristics:
- Supports multiple capture interfaces.
- Can store additional packet metadata.
- Supports interface information and capture statistics.
- Commonly used as Wireshark's default capture format.

File extension: `.pcapng`

## 4. Procedure to Save a Capture File

### Step 1: Open Wireshark

Launch Wireshark on your computer.

### Step 2: Select a Network Interface

Choose an authorised active network interface.

### Step 3: Start Packet Capture

Double-click the selected interface to begin capturing traffic.

### Step 4: Generate Network Activity

Open Command Prompt and execute:

`nslookup google.com`

This generates DNS traffic.

### Step 5: Stop Capture

Click the red Stop button in Wireshark.

### Step 6: Save the Capture

1. Open the File menu.
2. Select Save As.
3. Choose the project capture directory.
4. Enter the filename:

`dns-traffic-capture.pcapng`

5. Select the appropriate capture file format if required.
6. Click Save.

## 5. Opening a Saved Capture File

1. Open Wireshark.
2. Select File.
3. Choose Open.
4. Browse to the saved capture file.
5. Select the `.pcap` or `.pcapng` file.
6. Click Open.
7. Inspect the previously captured packets.

## 6. Useful Display Filters

| Filter | Purpose |
|---|---|
| `dns` | DNS packets |
| `tcp` | TCP packets |
| `udp` | UDP packets |
| `tls` | TLS packets |
| `icmp` | ICMP packets |
| `arp` | ARP packets |

## 7. Recommended Project Organisation

```text
Network-Traffic-Analysis/
└── 7-PCAP-Files/
    ├── dns-traffic-capture.pcapng
    ├── tcp-traffic-capture.pcapng
    ├── tls-traffic-capture.pcapng
    └── live-traffic-capture.pcapng
```

Only include captures that you actually generated and reviewed.

## 8. PCAP Security Considerations

Packet captures may contain sensitive information such as:
- Internal IP addresses.
- MAC addresses.
- DNS queries.
- Network details.
- Unencrypted application data.

Before uploading capture files to a public GitHub repository:
- Review the packet contents.
- Remove or anonymise sensitive information.
- Avoid publishing credentials or private communications.
- Use small, relevant sample captures where possible.

## 9. Learning Outcomes

- Understand PCAP and PCAPNG formats.
- Save captured traffic using Wireshark.
- Open and inspect previously saved captures.
- Organise capture files for future analysis.
- Understand the privacy risks of packet capture files.

## 10. Conclusion

Saving packet capture files is an important part of network analysis. PCAP and PCAPNG files allow analysts to preserve network evidence, perform detailed investigations and review traffic at a later time.

---

**Category:** Wireshark Traffic Capture  
**Topic:** 2.4 – Saving PCAP Files  
**Documentation Type:** Practical Lab  
**Status:** Practical verification pending.