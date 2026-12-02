# 4.1 DNS Traffic Analysis

## 1. Overview

DNS (Domain Name System) translates domain names into IP addresses, enabling devices to locate servers and communicate over a network.

## 2. Objectives

- Capture DNS traffic using Wireshark.
- Identify DNS queries and responses.
- Analyse DNS packet details.
- Identify domain names and resolved IP addresses.
- Investigate unusual DNS requests.

## 3. Tools Used

- Kali Linux
- Wireshark
- nslookup

## 4. Practical Implementation

### Step 1: Generate DNS Traffic

Execute DNS lookup commands in Kali Linux:

`nslookup google.com`

`nslookup youtube.com`

`nslookup github.com`

### Step 2: Capture DNS Packets

1. Open Wireshark.
2. Select the active network interface.
3. Start packet capture.
4. Execute DNS lookup commands.
5. Observe the generated DNS packets.

### Step 3: Apply Wireshark Filters

| Display Filter | Purpose |
|---|---|
| `dns` | Display DNS packets |
| `dns.flags.response == 0` | DNS queries |
| `dns.flags.response == 1` | DNS responses |
| `udp.port == 53` | UDP DNS traffic |
| `dns.qry.type == 1` | IPv4 A-record queries |
| `dns.qry.type == 28` | IPv6 AAAA-record queries |

### Step 4: Analyse DNS Packets

Inspect the following fields:

- Source IP address
- Destination IP address
- DNS transaction ID
- Requested domain name
- Query type
- Response code
- Resolved IP address
- TTL value

### Step 5: Investigate DNS Traffic

Identify DNS query patterns, repeated domain requests, unexpected DNS servers and unusual response codes.
![alt text](image.png)
![alt text](image-1.png)
![alt text](image-2.png)
![alt text](image-3.png)
## 5. Key Learning Outcomes

- Generated DNS traffic using Kali Linux.
- Captured DNS packets using Wireshark.
- Identified DNS queries and responses.
- Analysed domain names and IP addresses.
- Applied DNS display filters.
- Understood basic DNS traffic investigation.

## 6. Conclusion

Successfully performed DNS traffic analysis using Wireshark. Captured and examined DNS queries and responses to understand domain resolution and identify important packet-level information.

---

**Category:** Protocol Analysis  
**Topic:** 4.1 – DNS Traffic Analysis  
**Documentation Type:** Practical  
**Status:** Completed