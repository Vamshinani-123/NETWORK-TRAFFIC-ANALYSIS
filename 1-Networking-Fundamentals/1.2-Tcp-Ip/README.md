# 1.2 TCP/IP Model

## 1. Overview

The Transmission Control Protocol/Internet Protocol (TCP/IP) model is a networking framework that describes how data is communicated across interconnected networks, including the Internet.

It consists of four layers. Each layer performs specific functions to support communication between devices.

## 2. Objectives

- Understand the four layers of the TCP/IP model.
- Identify the responsibilities of each layer.
- Understand common protocols used at each layer.
- Learn how data travels across a network.
- Understand the relationship between the TCP/IP and OSI models.

## 3. Four Layers of the TCP/IP Model

| Layer | Name | Main Function |
|---|---|---|
| 4 | Application | Provides network services and application-level communication. |
| 3 | Transport | Provides end-to-end data delivery. |
| 2 | Internet | Handles logical addressing and packet routing. |
| 1 | Network Access | Handles local network communication and physical transmission. |

## 4. Detailed Explanation

### Layer 4 – Application

Provides protocols and services used by network applications.

Examples:
- HTTP and HTTPS
- DNS
- FTP
- SMTP
- DHCP
- SSH

### Layer 3 – Transport

Provides communication between source and destination applications.

Protocols:
- TCP: Connection-oriented and reliable data delivery.
- UDP: Connectionless communication with low overhead.

Important functions:
- Segmentation
- Port addressing
- Flow control
- Error detection

### Layer 2 – Internet

Handles IP addressing and routing packets between networks.

Protocols:
- IPv4
- IPv6
- ICMP

### Layer 1 – Network Access

Responsible for transmitting data over the local network medium.

Examples:
- Ethernet
- Wi-Fi
- MAC addressing
- Network interface technologies

## 5. Data Encapsulation

As data moves from the Application layer to the Network Access layer, protocol headers are added.

| TCP/IP Layer | Data Unit |
|---|---|
| Application | Data |
| Transport | Segment (TCP) / Datagram (UDP) |
| Internet | Packet |
| Network Access | Frame / Bits |

The receiving device performs decapsulation to process the received data.

## 6. TCP/IP Model vs OSI Model

| OSI Model | TCP/IP Model |
|---|---|
| 7 layers | 4 layers |
| Conceptual reference model | Practical protocol architecture |
| Developed by ISO | Developed through DARPA/ARPANET research |
| Separates Session and Presentation | Includes their functions within Application |
| Separates Physical and Data Link | Combines them into Network Access |

## 7. Practical Relevance to Wireshark

Wireshark can capture and analyse protocols associated with the TCP/IP model.

Examples:
- Application: DNS, HTTP and TLS.
- Transport: TCP and UDP.
- Internet: IPv4, IPv6 and ICMP.
- Network Access: Ethernet and Wi-Fi frames.

## 8. Key Learning Outcomes

- Understand the four TCP/IP layers.
- Identify important network protocols.
- Understand packet encapsulation.
- Explain the relationship between TCP/IP and OSI.
- Recognise TCP/IP protocol information in Wireshark.

## 9. Conclusion

The TCP/IP model explains how devices communicate across interconnected networks. It forms the foundation of Internet communication and is essential for network administration, troubleshooting and cybersecurity.

---

**Category:** Networking Fundamentals  
**Topic:** 1.2 – TCP/IP Model  
**Documentation Type:** Technical Theory  
**Status:** Completed