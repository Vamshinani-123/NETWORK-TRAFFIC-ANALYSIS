# 4.3 HTTPS Traffic Analysis

## 1. Overview

HTTPS (Hypertext Transfer Protocol Secure) is a secure version of HTTP that uses TLS encryption to protect communication between web clients and servers. It commonly operates over TCP port 443.

## 2. Objectives

- Understand HTTPS communication.
- Capture encrypted HTTPS traffic using Wireshark.
- Identify TLS handshake packets.
- Analyse source and destination IP addresses.
- Identify TLS versions and server communication.

## 3. Tools Used

- Kali Linux
- Windows 10
- Wireshark
- Web Browser

## 4. Practical Implementation

### Step 1: Generate HTTPS Traffic

Open a web browser and visit:

`https://www.google.com`

### Step 2: Capture HTTPS Packets

1. Open Wireshark.
2. Select the active network interface.
3. Start packet capture.
4. Access the HTTPS website.
5. Observe the generated packets.
![alt text](image.png)


### Step 3: Apply Wireshark Filters

| Display Filter | Purpose |
|---|---|
| `tls` | Display TLS packets |
| `tcp.port == 443` | Display TCP port 443 traffic |
| `tls.handshake` | Display TLS handshake packets |
| `tls.handshake.type == 1` | Identify Client Hello |
| `tls.handshake.type == 2` | Identify Server Hello |
| `dns` | Examine related DNS traffic |

### Step 4: Analyse HTTPS Packets

Inspect the following fields:

- Source IP address
- Destination IP address
- Source and destination ports
- TLS version
- Client Hello
- Server Hello
- Server Name Indication (SNI), if visible
- Certificate information, if available
- TLS application data

### Step 5: Investigate HTTPS Traffic

Examine the TLS handshake, identify the client-server communication and verify that application data is encrypted.

Unlike unencrypted HTTP, HTTPS generally does not expose readable HTTP requests or response contents in an ordinary packet capture.

## 5. Key Learning Outcomes

- Generated HTTPS traffic using a web browser.
- Captured TLS packets using Wireshark.
- Identified TLS handshake messages.
- Examined encrypted application data.
- Analysed secure client-server communication.

## 6. Conclusion

Successfully performed HTTPS traffic analysis using Wireshark. Captured and examined TLS communication to understand encrypted web traffic, handshake procedures and secure network communication.

---

**Category:** Protocol Analysis  
**Topic:** 4.3 – HTTPS Traffic Analysis  
**Documentation Type:** Practical  
**Status:** Completed