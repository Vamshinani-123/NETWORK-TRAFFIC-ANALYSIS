# 5.3 Service Detection Using Nmap

## 1. Overview

Service Detection is a network reconnaissance technique used to identify services and their version information running on open ports. It helps security analysts understand the applications exposed by a target system and identify potentially outdated services.

## 2. Objectives

- Identify services running on open ports.
- Detect service versions.
- Understand service identification techniques.
- Perform service detection using Nmap.
- Analyse service communication using Wireshark.

## 3. Tools Used

- Kali Linux
- Windows 10
- Nmap
- Wireshark

## 4. Practical Implementation

### Step 1: Identify Target IP Address

In Windows PowerShell, execute:

`ipconfig`

Identify the target system's IPv4 address.

### Step 2: Perform Service Detection

In Kali Linux, execute:

`nmap -sV <Target-IP>`

This identifies services and attempts to determine their versions on discovered open ports.

### Step 3: Detect Services on Specific Ports

`nmap -sV -p 21,22,80,443 <Target-IP>`

### Step 4: Perform Detailed Service Detection

`nmap -sV --version-intensity 7 <Target-IP>`

This increases the intensity of service version detection probes.

### Step 5: Capture Service Detection Traffic

1. Open Wireshark.
2. Select the active network interface.
3. Start packet capture.
4. Execute the Nmap service detection command.
5. Observe the generated network traffic.

### Step 6: Apply Wireshark Filters

| Display Filter | Purpose |
|---|---|
| `tcp` | Display TCP traffic |
| `tcp.flags.syn == 1` | Identify SYN packets |
| `tcp.port == 80` | HTTP communication |
| `tcp.port == 443` | HTTPS communication |
| `tcp.port == 21` | FTP communication |
| `tcp.port == 22` | SSH communication |

### Step 7: Analyse Results
![alt text](image-3.png)

Examine:

- Open port numbers.
- Detected service names.
- Service version information.
- Protocol details.
- Target IP address.
- Unexpected or outdated services.

## 5. Key Learning Outcomes

- Identified services running on open ports.
- Detected service version information using Nmap.
- Examined network service communication.
- Captured service detection traffic using Wireshark.
- Understood the importance of service enumeration in security assessments.

## 6. Conclusion

Successfully performed service detection using Nmap and Wireshark. Identified network services and their version information to understand exposed services and support vulnerability assessment.

---

**Category:** Networking Scanning  
**Topic:** 5.3 – Service Detection  
**Documentation Type:** Practical  
**Status:** Completed