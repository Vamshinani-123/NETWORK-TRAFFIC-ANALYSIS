# 2.2 Wireshark Interface Selection

## 1. Overview

A network interface is a hardware or virtual connection that allows a computer to communicate with other devices over a network.

Wireshark uses available network interfaces to capture packets travelling through the selected interface.

Selecting the correct interface is essential for collecting relevant network traffic.

## 2. Objectives

- Understand network interfaces.
- Identify available interfaces in Wireshark.
- Select the correct interface for packet capture.
- Understand Wi-Fi, Ethernet and virtual network adapters.
- Verify that packets are being captured.

## 3. Common Network Interfaces

### 3.1 Wi-Fi Interface

Used for wireless network communication.

Examples:
- Laptop Wi-Fi adapter.
- Wireless network connection.
- Mobile hotspot connection.

### 3.2 Ethernet Interface

Used for wired network communication through an Ethernet cable.

Examples:
- LAN connection.
- Desktop Ethernet adapter.
- Wired network connection.

### 3.3 Loopback Interface

Used for communication within the same computer.

The loopback address commonly used in IPv4 is:

`127.0.0.1`

### 3.4 Virtual Network Interfaces

Virtual interfaces are created by virtualisation software or other networking applications.

Examples:
- VirtualBox Host-Only Network.
- VirtualBox NAT-related interfaces.
- VMware virtual adapters.

These interfaces are useful when analysing traffic in a virtual lab.

## 4. Steps to Select a Network Interface

1. Open Wireshark.
2. Locate the available network interfaces on the welcome screen.
3. Identify the interface currently connected to your network.
4. Select the appropriate Wi-Fi, Ethernet or virtual adapter.
5. Double-click the interface or select it and start capturing.
6. Generate network activity, such as opening a website.
7. Check whether packets appear in the packet list.

## 5. How to Identify the Correct Interface

Before selecting an interface, check its traffic activity.

- An active interface may show a moving traffic graph.
- Wi-Fi usually represents wireless connectivity.
- Ethernet usually represents a wired connection.
- Virtual adapters may represent a virtual machine network.

You can also check your network configuration.

### Windows Command

`ipconfig /all`

This displays network adapters and their IP configurations.

### Linux Command

`ip link show`

This displays available network interfaces.

## 6. Practical Verification

After selecting an interface:

1. Start packet capture.
2. Open a browser.
3. Visit `https://example.com`.
4. Return to Wireshark.
5. Confirm that packets are appearing.
6. Stop the capture after collecting the required traffic.

## 7. Useful Display Filters

| Filter | Purpose |
|---|---|
| `dns` | DNS traffic |
| `tcp` | TCP packets |
| `udp` | UDP packets |
| `tls` | TLS traffic |
| `icmp` | ICMP packets |
| `arp` | ARP packets |

## 8. Common Problems

### No Interfaces Available
- Check whether Npcap is installed.
- Check whether the Npcap service and driver are working.
- Restart Wireshark with appropriate permissions if needed.

### No Packets Appearing
- Verify that the correct interface is selected.
- Generate network activity.
- Check whether the interface is connected and active.

### Multiple Interfaces Available
- Check the IP address using `ipconfig /all`.
- Compare it with the network adapter shown in Wireshark.
- Select the interface carrying the traffic you want to analyse.

## 9. Security Considerations

- Capture only authorised network traffic.
- Avoid collecting private communications belonging to other users.
- Protect packet capture files from unauthorised access.
- Review captures before publishing them to GitHub.

## 10. Conclusion

Selecting the correct network interface is an important step in Wireshark traffic analysis. Understanding physical and virtual interfaces helps ensure that relevant packets are captured for network troubleshooting and cybersecurity investigations.

---

**Category:** Wireshark Traffic Capture  
**Topic:** 2.2 – Interface Selection  
**Documentation Type:** Practical Lab  
**Status:** Practical verification pending.