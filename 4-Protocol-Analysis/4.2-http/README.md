# 4.2 HTTP Traffic Analysis

## 1. Overview

HTTP (Hypertext Transfer Protocol) is an application-layer protocol used for communication between web clients and servers. It enables the transfer of web pages, images and other resources. HTTP commonly uses TCP port 80.

## 2. Objectives

- Understand HTTP communication.
- Capture HTTP packets using Wireshark.
- Identify HTTP requests and responses.
- Analyse HTTP methods and status codes.
- Inspect web server communication.

## 3. Tools Used

- Kali Linux
- Windows 10
- Wireshark
- Web Browser

## 4. Practical Implementation

### Step 1: Generate HTTP Traffic

Open a web browser on a system and visit an HTTP website, such as:

`http://neverssl.com`

### Step 2: Capture HTTP Packets

1. Open Wireshark.
2. Select the active network interface.
3. Start packet capture.
4. Access the HTTP website.
5. Observe the generated packets.

### Step 3: Apply Wireshark Filters

| Display Filter | Purpose |
|---|---|
| `http` | Display HTTP packets |
| `tcp.port == 80` | Display TCP port 80 traffic |
| `http.request` | Display HTTP requests |
| `http.response` | Display HTTP responses |
| `http.request.method == "GET"` | Identify GET requests |
| `http.response.code == 200` | Identify successful HTTP responses |

### Step 4: Analyse HTTP Packets

Inspect the following fields:

- Source IP address
- Destination IP address
- Source and destination ports
- HTTP request method
- Host header
- Request URI
- HTTP version
- Response status code
- Content type

### Step 5: Investigate HTTP Traffic

Identify HTTP methods such as GET and POST, examine server responses, and investigate unusual requests or unexpected HTTP status codes.
![alt text](image.png)
![alt text](image-1.png)

## 5. Key Learning Outcomes

- Generated HTTP traffic using a web browser.
- Captured HTTP packets using Wireshark.
- Identified HTTP requests and responses.
- Analysed HTTP methods and status codes.
- Examined web client-server communication.

## 6. Conclusion

Successfully performed HTTP traffic analysis using Wireshark. Captured and examined HTTP requests and responses to understand web communication and application-layer packet analysis.

---

**Category:** Protocol Analysis  
**Topic:** 4.2 – HTTP Traffic Analysis  
**Documentation Type:** Practical  
**Status:** Completed