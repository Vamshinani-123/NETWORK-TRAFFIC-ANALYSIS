# 2.1 Wireshark Installation

## 1. Overview

Wireshark is an open-source network protocol analyser used to capture, inspect and analyse network traffic.

It helps network administrators and cybersecurity professionals understand how devices communicate and investigate network-related issues.

Official Website: https://www.wireshark.org/

## 2. Objectives

- Understand the purpose of Wireshark.
- Download Wireshark from its official website.
- Install Wireshark on Windows.
- Install the required Npcap packet-capture driver.
- Verify the installation.
- Prepare the environment for network traffic analysis.

## 3. System Requirements

Recommended environment:

- Operating System: Windows 10 or Windows 11 (64-bit)
- Administrator privileges for installation
- Internet connection
- Sufficient disk space
- Compatible network adapter

## 4. Download Wireshark

1. Open the official website: https://www.wireshark.org/download.html
2. Navigate to the Windows Installer section.
3. Select the 64-bit Windows Installer.
4. Download the installation file.
5. Verify that the installer was downloaded successfully.

**Security Note:** Download Wireshark only from its official website or a trusted distribution source.

## 5. Install Wireshark

1. Locate the downloaded installer.
2. Double-click the installer.
3. Accept the licence agreement.
4. Keep the recommended installation components selected.
5. Continue through the installation wizard.
6. Install Npcap when prompted.
7. Complete the installation.

## 6. Npcap Installation

Npcap is a packet-capture driver that allows Wireshark to capture network traffic on supported Windows network interfaces.

During installation:

1. Accept the Npcap licence agreement.
2. Keep the recommended settings unless your environment requires otherwise.
3. Complete the Npcap installation.
4. Return to the Wireshark installer if necessary.

**Important:** Npcap is generally required for live packet capture on Windows. Without a working capture driver, live interfaces may not be available.

## 7. Verify Wireshark Installation

1. Launch Wireshark.
2. Check whether available network interfaces appear.
3. Select an interface such as Wi-Fi or Ethernet.
4. Start a short capture on your own network.
5. Generate normal network activity, such as opening a website.
6. Stop the capture and confirm that packets are displayed.

## 8. Basic Wireshark Interface

Important interface sections:

- **Menu Bar:** Provides access to capture, analysis and configuration options.
- **Toolbar:** Contains frequently used controls.
- **Display Filter Bar:** Filters captured packets.
- **Packet List Pane:** Displays captured packets.
- **Packet Details Pane:** Shows protocol information for a selected packet.
- **Packet Bytes Pane:** Displays packet data in hexadecimal and ASCII formats.

## 9. Initial Display Filters

| Filter | Purpose |
|---|---|
| `dns` | Display DNS packets |
| `http` | Display HTTP packets |
| `tls` | Display TLS packets |
| `tcp` | Display TCP packets |
| `udp` | Display UDP packets |
| `icmp` | Display ICMP packets |
| `arp` | Display ARP packets |

## 10. Security and Privacy Considerations

- Capture traffic only on networks and devices you own or are authorised to monitor.
- Avoid collecting other users' private communications.
- Protect packet capture files because they may contain sensitive information.
- Use HTTPS for normal web browsing.
- Remove or anonymise sensitive information before publishing evidence on GitHub.

## 11. Expected Learning Outcomes

After completing this activity, the learner should be able to:

- Explain the purpose of Wireshark.
- Install Wireshark on Windows.
- Understand the role of Npcap.
- Identify available network interfaces.
- Start and stop a packet capture.
- Recognise the main sections of the Wireshark interface.

## 12. Conclusion

Wireshark installation is the first step toward practical network traffic analysis. With Wireshark and Npcap configured correctly, network packets can be captured and examined for troubleshooting, protocol analysis and cybersecurity investigations.

---

**Category:** Wireshark Traffic Capture  
**Topic:** 2.1 – Wireshark Installation  
**Documentation Type:** Practical Lab  
**Status:** Installation and verification to be completed with actual lab evidence.