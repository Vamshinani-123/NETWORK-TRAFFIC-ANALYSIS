# 4.4 TCP Traffic Analysis

## 1. Overview

Transmission Control Protocol (TCP) is a connection-oriented transport-layer protocol that provides reliable data transmission between devices. It uses acknowledgements, sequence numbers and retransmissions to ensure data delivery.

## 2. Objectives

- Understand TCP communication.
- Capture TCP packets using Wireshark.
- Identify the TCP three-way handshake.
- Analyse TCP flags and port numbers.
- Understand packet transmission and acknowledgements.

## 3. Tools Used

- Kali Linux
- Windows 10
- Wireshark
- Ping and Web Browser

## 4. Practical Implementation

### Step 1: Generate TCP Traffic

Open a terminal and execute:

`curl http://neverssl.com`

Alternatively, access an HTTP website using a web browser.

### Step 2: Capture TCP Packets

1. Open Wireshark.
2. Select the active network interface.
3. Start packet capture.
4. Generate TCP traffic.
5. Observe the captured packets.

### Step 3: Apply Wireshark Filters

| Display Filter | Purpose |
|---|---|
| `tcp` | Display TCP packets |
| `tcp.flags.syn == 1` | Identify SYN packets |
| `tcp.flags.ack == 1` | Identify ACK packets |
| `tcp.flags.fin == 1` | Identify FIN packets |
| `tcp.flags.reset == 1` | Identify RST packets |
| `tcp.port == 80` | Display HTTP TCP traffic |
| `tcp.port == 443` | Display HTTPS TCP traffic |

### Step 4: Analyse TCP Three-Way Handshake
![alt text](image.png)
![alt text](image-1.png)

Inspect the connection establishment process:

1. SYN – Client requests a TCP connection.
2. SYN-ACK – Server acknowledges the request.
3. ACK – Client confirms the connection.

### Step 5: Investigate TCP Packets

Inspect the following fields:

- Source IP address
- Destination IP address
- Source port
- Destination port
- Sequence number
- Acknowledgement number
- TCP flags
- Window size
- Payload length

## 5. Key Learning Outcomes

- Generated and captured TCP traffic.
- Identified TCP three-way handshake packets.
- Analysed TCP flags and port numbers.
- Examined sequence and acknowledgement numbers.
- Understood reliable TCP communication.

## 6. Conclusion

Successfully performed TCP traffic analysis using Wireshark. Captured and examined TCP packets to understand connection establishment, acknowledgements and reliable data transmission.

---

**Category:** Protocol Analysis  
**Topic:** 4.4 – TCP Traffic Analysis  
**Documentation Type:** Practical  
**Status:** Completed