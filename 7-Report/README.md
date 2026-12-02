# NETWORK TRAFFIC ANALYSIS USING WIRESHARK

## 1. Project Overview

Network Traffic Analysis is the process of capturing, monitoring and examining network packets to understand communication between connected devices. This project uses Wireshark and Nmap to investigate network protocols, identify active hosts, examine network services and analyse potentially suspicious traffic.

## 2. Project Objectives

- Understand network communication and protocols.
- Capture and analyse packets using Wireshark.
- Investigate TCP, UDP, HTTP, HTTPS, DNS, ICMP and ARP traffic.
- Identify active hosts and open network ports.
- Perform service and operating system detection.
- Investigate unusual network communication patterns.
- Develop practical network troubleshooting and security analysis skills.

## 3. Tools and Technologies Used

| Tool | Purpose |
|---|---|
| Wireshark | Network packet capture and analysis |
| Kali Linux | Security testing environment |
| Windows 10 | Target system and traffic generation |
| Windows 7 | Additional testing environment |
| Nmap | Host discovery and network scanning |
| nslookup | DNS investigation |
| PowerShell | Windows network configuration |

## 4. Practical Activities Performed

### 4.1 Network Traffic Capture

Captured network packets using Wireshark by selecting active network interfaces and generating traffic between virtual machines.

### 4.2 Protocol Analysis

Investigated the following protocols:

| Protocol | Analysis Performed |
|---|---|
| DNS | Domain resolution and DNS queries |
| HTTP | Web requests and server responses |
| HTTPS | Encrypted web communication and TLS handshake |
| TCP | Connection establishment and TCP flags |
| UDP | Connectionless communication |
| ICMP | Network connectivity and diagnostic messages |
| ARP | IP-to-MAC address resolution |

### 4.3 Network Scanning

Performed network reconnaissance using Nmap.

Activities included:

- Host Discovery – Identified reachable devices.
- Port Scanning – Examined open, closed and filtered ports.
- Service Detection – Identified network services and versions.
- OS Detection – Investigated target operating system fingerprints.

### 4.4 Traffic Investigation

Performed network traffic investigation using Wireshark.

Activities included:

- Suspicious Traffic Analysis – Examined unusual network communication.
- TCP Investigation – Analysed connection attempts, retransmissions and resets.
- DNS Investigation – Examined DNS queries, responses and unusual domain requests.

## 5. Wireshark Display Filters Used

| Protocol / Activity | Display Filter |
|---|---|
| DNS | `dns` |
| HTTP | `http` |
| HTTPS / TLS | `tls` |
| TCP | `tcp` |
| UDP | `udp` |
| ICMP | `icmp` |
| ARP | `arp` |
| TCP SYN | `tcp.flags.syn == 1` |
| TCP Reset | `tcp.flags.reset == 1` |
| DNS Queries | `dns.flags.response == 0` |
| DNS Responses | `dns.flags.response == 1` |
| TCP Retransmissions | `tcp.analysis.retransmission` |

## 6. Investigation and Observations

During the practical activities, network packets were examined to understand communication between source and destination devices.

The following information was investigated:

- Source and destination IP addresses.
- Source and destination MAC addresses.
- Network protocols and port numbers.
- DNS query names and resolved IP addresses.
- TCP flags and connection behaviour.
- HTTP request methods and response codes.
- TLS handshake communication.
- ARP requests and replies.
- Unusual packet patterns and network responses.

## 7. Security Applications

The techniques demonstrated in this project are useful for:

- Network troubleshooting.
- Network reconnaissance.
- Protocol-level investigation.
- Identifying unexpected network services.
- Investigating unusual DNS requests.
- Analysing suspicious connection attempts.
- Supporting basic network security monitoring.

## 8. Challenges and Troubleshooting

During practical implementation, the following areas required attention:

- Network interface selection.
- Virtual machine network connectivity.
- IP address configuration.
- Packet capture visibility.
- DNS resolution issues.
- Identifying the correct Wireshark display filters.
- Understanding differences between encrypted and unencrypted traffic.

These activities improved practical troubleshooting and network investigation skills.

## 9. Key Learning Outcomes

- Developed practical knowledge of network protocols.
- Captured and analysed real network packets.
- Understood TCP and UDP communication.
- Investigated DNS and web traffic.
- Performed network scanning using Nmap.
- Identified network services and operating system fingerprints.
- Analysed suspicious network communication.
- Improved Wireshark packet investigation skills.

## 10. Conclusion

The Network Traffic Analysis project provided practical experience in packet capture, protocol analysis, network scanning and traffic investigation using Wireshark and Nmap.

By working with Kali Linux and Windows virtual machines, different network communication patterns were examined to understand how devices exchange information.

This project strengthened practical knowledge of networking fundamentals and introduced essential techniques used in network security analysis and cybersecurity investigations.

---

**Project Title:** Network Traffic Analysis Using Wireshark  
**Category:** Cybersecurity / Network Security  
**Tools:** Wireshark, Nmap, Kali Linux, Windows  
**Documentation Type:** Final Project Report  
**Status:** Practical Activities Completed