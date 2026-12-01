# 1.1 OSI (Open Systems Interconnection) Model

## 1. Overview

The Open Systems Interconnection (OSI) model is a seven-layer conceptual framework developed by the International Organization for Standardization (ISO). It explains how data is transmitted and received between devices over a network.

Each layer performs a specific function and works with adjacent layers to enable network communication.

## 2. Objectives

- Understand the seven layers of the OSI model.
- Learn the responsibilities of each layer.
- Identify common protocols and networking technologies.
- Understand data encapsulation and decapsulation.
- Apply OSI concepts to network troubleshooting and packet analysis.

## 3. Seven Layers of the OSI Model

| Layer | Name | Function |
|---|---|---|
| 7 | Application | Provides network services to applications. |
| 6 | Presentation | Handles data translation, formatting, encryption and compression. |
| 5 | Session | Establishes, manages and terminates communication sessions. |
| 4 | Transport | Provides end-to-end data delivery and transport reliability. |
| 3 | Network | Handles logical addressing and packet routing. |
| 2 | Data Link | Handles framing and MAC addressing. |
| 1 | Physical | Transmits raw bits through physical or wireless media. |

## 4. Detailed Explanation

### Layer 7 – Application
Provides network services used by applications.

Examples: HTTP, HTTPS, DNS, FTP and SMTP.

### Layer 6 – Presentation
Handles data representation, translation, encryption and compression.

Examples: Data encoding and encryption-related functions.

### Layer 5 – Session
Establishes, maintains and terminates communication sessions between applications.

### Layer 4 – Transport
Provides end-to-end communication, segmentation and flow control.

Protocols: TCP and UDP.

### Layer 3 – Network
Handles logical addressing and routing between different networks.

Examples: IPv4, IPv6 and ICMP.

### Layer 2 – Data Link
Handles local network communication, framing and MAC addressing.

Examples: Ethernet and IEEE 802.11 MAC.

### Layer 1 – Physical
Transmits raw binary bits through physical or wireless communication media.

Examples: Ethernet cables, fibre-optic cables and radio signals.

## 5. Data Encapsulation

Encapsulation is the process of adding protocol information as data moves down the OSI layers at the sender.

| Layer | Protocol Data Unit |
|---|---|
| Application | Data |
| Presentation | Data |
| Session | Data |
| Transport | Segment (TCP) / Datagram (UDP) |
| Network | Packet |
| Data Link | Frame |
| Physical | Bits |

At the receiving device, the reverse process is called decapsulation.

## 6. OSI Model in Network Troubleshooting

The OSI model helps identify the possible source of network problems.

- Physical: Cable or wireless connectivity failure.
- Data Link: MAC addressing or frame-related issues.
- Network: IP addressing or routing problems.
- Transport: TCP connection or port-related issues.
- Session: Communication session interruption.
- Presentation: Data formatting or encryption issues.
- Application: DNS or application service failure.

## 7. Practical Relevance to Wireshark

Wireshark is a network protocol analyser used to capture and inspect network packets.

Examples of protocol information visible in Wireshark:

- Ethernet II – Data Link layer.
- IPv4 / IPv6 – Network layer.
- TCP / UDP – Transport layer.
- DNS / HTTP – Application layer.

Wireshark allows analysts to examine packet headers, addresses, ports and protocol details.

## 8. Key Learning Outcomes

- Understand all seven OSI layers.
- Identify the purpose of each layer.
- Explain encapsulation and decapsulation.
- Recognise common network protocols.
- Apply OSI concepts to network analysis and troubleshooting.

## 9. Conclusion

The OSI model provides a structured understanding of network communication. It is an essential foundation for networking, network troubleshooting, packet analysis and cybersecurity.

---

**Category:** Networking Fundamentals  
**Topic:** 1.1 – OSI Model  
**Documentation Type:** Technical Theory  
**Status:** Completed