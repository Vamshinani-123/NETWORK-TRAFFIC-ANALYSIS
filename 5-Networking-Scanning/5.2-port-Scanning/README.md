# 5.2 Port Scanning Using Nmap

## 1. Overview

Port Scanning is a network reconnaissance technique used to identify open, closed and filtered ports on a target system. It helps security analysts understand which network services are accessible on a device.

## 2. Objectives

- Understand port scanning techniques.
- Identify open and closed ports.
- Discover running network services.
- Perform TCP port scanning using Nmap.
- Analyse scanning traffic using Wireshark.

## 3. Tools Used

- Kali Linux
- Windows 10
- Nmap
- Wireshark

## 4. Practical Implementation

### Step 1: Identify Target IP Address

In Windows PowerShell, execute:

`ipconfig`

In Kali Linux, execute:

`ip addr`

Identify the target system's IP address.

### Step 2: Perform Basic Port Scan

Execute in Kali Linux:

`nmap <Target-IP>`

This scans the most common 1,000 TCP ports by default.

### Step 3: Scan Specific Ports

`nmap -p 80,443,21,22 <Target-IP>`

### Step 4: Scan All TCP Ports

`nmap -p- <Target-IP>`

This scans all 65,535 TCP ports.

### Step 5: Identify Service Versions

`nmap -sV <Target-IP>`

This attempts to identify services and their versions on discovered ports.

### Step 6: Capture Scanning Traffic

1. Open Wireshark.
2. Select the active network interface.
3. Start packet capture.
4. Execute the Nmap scanning commands.
5. Observe the generated TCP packets.

### Step 7: Apply Wireshark Filters

| Display Filter | Purpose |
|---|---|
| `tcp` | Display TCP traffic |
| `tcp.flags.syn == 1` | Identify SYN packets |
| `tcp.flags.reset == 1` | Identify RST packets |
| `tcp.dstport == 80` | Traffic to port 80 |
| `tcp.dstport == 443` | Traffic to port 443 |
| `tcp.port == 22` | Traffic involving port 22 |

### Step 8: Analyse Results
![alt text](image.png)
![alt text](image-1.png)
Examine:

- Open ports.
- Closed ports.
- Filtered ports.
- Service names.
- Service versions.
- TCP SYN and RST responses.

## 5. Common Port States

| State | Meaning |
|---|---|
| Open | A service is accepting connections |
| Closed | The port is reachable but no service is listening |
| Filtered | Nmap cannot determine the port state because probes are filtered |

## 6. Key Learning Outcomes

- Performed TCP port scanning using Nmap.
- Identified open, closed and filtered ports.
- Discovered network services.
- Captured scanning packets using Wireshark.
- Analysed TCP responses during port scanning.

## 7. Conclusion

Successfully performed port scanning using Nmap and Wireshark. Identified accessible network ports, examined service information and analysed TCP communication to understand network reconnaissance.

---

**Category:** Networking Scanning  
**Topic:** 5.2 – Port Scanning  
**Documentation Type:** Practical  
**Status:** Completed