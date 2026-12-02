# 6.3 DNS Traffic Investigation Using Wireshark

## 1. Overview

DNS Traffic Investigation involves monitoring and analysing DNS queries and responses to identify unusual domain requests, unexpected DNS servers and potentially suspicious domain resolution activities.

## 2. Objectives

- Investigate DNS query and response patterns.
- Identify frequently requested domains.
- Analyse DNS response codes.
- Detect unusual domain requests.
- Identify potential DNS tunnelling indicators.

## 3. Tools Used

- Kali Linux
- Windows 10
- Wireshark
- nslookup

## 4. Practical Implementation

### Step 1: Generate DNS Traffic

Execute in Kali Linux:

`nslookup google.com`

`nslookup youtube.com`

`nslookup github.com`

### Step 2: Capture DNS Packets

1. Open Wireshark.
2. Select the active network interface.
3. Start packet capture.
4. Execute DNS lookup commands.
5. Observe DNS queries and responses.

### Step 3: Apply Wireshark Filters

| Display Filter | Purpose |
|---|---|
| `dns` | Display DNS packets |
| `dns.flags.response == 0` | Identify DNS queries |
| `dns.flags.response == 1` | Identify DNS responses |
| `dns.flags.rcode != 0` | Identify DNS error responses |
| `dns.qry.type == 1` | Identify A-record queries |
| `dns.qry.type == 28` | Identify AAAA-record queries |
| `udp.port == 53` | Display UDP DNS traffic |

### Step 4: Analyse DNS Packets

Examine:

- Source IP address.
- Destination IP address.
- Requested domain name.
- DNS transaction ID.
- Query record type.
- Response code.
- Resolved IP address.
- TTL value.

### Step 5: Investigate Suspicious DNS Activity
![alt text](image.png)

Look for:

- Repeated requests to unusual domains.
- Long or randomly generated domain names.
- Unexpected DNS resolver addresses.
- High DNS query frequency.
- Unusual DNS response patterns.
- Potential DNS tunnelling indicators.

These observations require further investigation before classifying traffic as malicious.

## 5. Key Learning Outcomes

- Captured and analysed DNS packets.
- Identified DNS queries and responses.
- Investigated domain resolution patterns.
- Examined DNS response codes and record types.
- Understood potential DNS security indicators.

## 6. Conclusion

Successfully performed DNS traffic investigation using Wireshark. Analysed DNS communication patterns and domain resolution activities to understand network monitoring and potential security threats.

---

**Category:** Traffic Investigation  
**Topic:** 6.3 – DNS Traffic Investigation  
**Documentation Type:** Practical  
**Status:** Completed