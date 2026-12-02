# 6.2 TCP Traffic Investigation Using Wireshark

## 1. Overview

TCP Traffic Investigation involves analysing Transmission Control Protocol packets to understand connection establishment, data transmission, acknowledgements, retransmissions and connection termination.

## 2. Objectives

- Investigate TCP communication patterns.
- Identify TCP connection attempts.
- Analyse TCP handshake and termination.
- Detect retransmissions and connection resets.
- Examine unusual TCP communication.

## 3. Tools Used

- Kali Linux
- Windows 10
- Wireshark
- Nmap

## 4. Practical Implementation

### Step 1: Generate TCP Traffic

Execute in Kali Linux:

`curl http://neverssl.com`

Alternatively, generate TCP connection attempts against your authorized lab system:

`nmap -sT -p 80,443 <Target-IP>`

### Step 2: Capture TCP Packets
![alt text](image.png)

1. Open Wireshark.
2. Select the active network interface.
3. Start packet capture.
4. Generate TCP traffic.
5. Observe the captured TCP packets.

### Step 3: Apply Wireshark Filters

| Display Filter | Purpose |
|---|---|
| `tcp` | Display TCP packets |
| `tcp.flags.syn == 1` | Identify SYN packets |
| `tcp.flags.ack == 1` | Identify ACK packets |
| `tcp.flags.fin == 1` | Identify FIN packets |
| `tcp.flags.reset == 1` | Identify RST packets |
| `tcp.analysis.retransmission` | Identify retransmissions |
| `tcp.analysis.duplicate_ack` | Identify duplicate acknowledgements |
| `tcp.stream eq 0` | Follow a specific TCP stream |

### Step 4: Analyse TCP Communication

Examine:

- Source and destination IP addresses.
- Source and destination ports.
- Sequence numbers.
- Acknowledgement numbers.
- TCP flags.
- Window size.
- Retransmitted packets.
- Connection termination.

### Step 5: Investigate TCP Anomalies

Look for:

- Repeated SYN connection attempts.
- Unexpected TCP resets.
- Excessive retransmissions.
- Repeated duplicate acknowledgements.
- Unusual connection patterns.

Investigate these observations in context before classifying them