# 🔍 Task 1 – Network Port Scanning & Reconnaissance

**Intern Name:** Kondiba Gangadhar Jogdand  
**Organization:** Elevate Labs  
**Date Completed:** August 4, 2025  

---

## 🎯 Objective

To perform a TCP SYN scan using Nmap over the local subnet to detect live hosts, open ports, and running services. Additionally, Wireshark was used to capture and inspect the packet-level behavior of the scan.

---

## 🛠 Tools Used

| Tool      | Purpose                                    |
|-----------|--------------------------------------------|
| **Nmap**      | Network port scanning, host discovery      |
| **Wireshark** | Network packet capture and protocol analysis |

---

## 🧪 Methodology

### 🔹 Step 1: Discover IP Range
- Local IP: `192.168.32.129`
- Subnet: `/24` ➝ Scan range: `192.168.32.0/24`

### 🔹 Step 2: TCP SYN Scan (Stealth Mode)
```bash
sudo nmap -sS 192.168.32.0/24 -oN initial_scan.txt
```

### 🔹 Step 3: Version Detection
```bash
sudo nmap -sV 192.168.32.1 192.168.32.2
```

### 🔹 Step 4: Wireshark Packet Analysis
- Filter used:
  ```
  tcp.flags.syn == 1 && tcp.flags.ack == 0
  ```
- Captured scan packets and server responses for port 53 and 7070

---

## 📊 Results

| IP Address     | Port | Service         | Version/Status      |
|----------------|------|------------------|----------------------|
| 192.168.32.1   | 7070 | ssl/realserver?  | Encrypted/Unknown    |
| 192.168.32.2   | 53   | dnsmasq          | v2.51 (Outdated)     |
| 192.168.32.254 | —    | —                | All ports filtered   |
| 192.168.32.129 | —    | —                | No open ports (local)|

---

## ⚠️ Risk Assessment

- Port `7070`: Unknown service – needs auditing.
- Port `53`: `dnsmasq 2.51` is vulnerable to RCE (CVE-2017-14491) and should be updated.
- Ports on `192.168.32.254`: Filtered – likely firewalled.

---

## 📁 Repository Structure

```
Task-1-Network-Scan/
├── initial_scan.txt                    # Nmap TCP SYN scan results
├── nmap_scan_capture.pcapng           # Wireshark packet capture file
├── screenshot_syn_packet.png          # Screenshot of SYN packet sent
├── screenshot_synack_response.png     # Screenshot of SYN-ACK response
└── README.md                           # This documentation file
```

---

## 📌 Key Concepts Covered

- TCP/IP Networking
- Port Scanning Techniques
- TCP SYN Scan Mechanism
- Packet Analysis via Wireshark
- Service Enumeration
- Network Reconnaissance
- Identifying Exposed and Vulnerable Services

---

## ✅ Outcome

- Successfully performed stealth scan across local subnet
- Identified active hosts and services
- Detected outdated DNS server with critical vulnerabilities
- Captured network behavior using Wireshark

---

> 📎 **Submitted as part of Elevate Labs Cybersecurity Internship – Task 1**