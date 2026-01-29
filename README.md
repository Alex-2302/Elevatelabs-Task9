## Task 9: Network Vulnerability Scanning

---

##  Objective
The objective of this task is to perform **network reconnaissance and vulnerability scanning** on a local network using scanning tools, identify open ports and running services, analyze potential risks, and document findings to understand network security posture.

---

## Tools Used
- **Nmap** (Primary Tool)

---

## Concepts Covered
- Network scanning
- Host discovery
- Port scanning
- Service enumeration
- OS detection
- Vulnerability analysis
- Risk interpretation
- Security documentation

---

##  Methodology

### 1  Scan Local Network
Identify live hosts in the local network.

nmap -sn 192.168.1.0/24

---

### 2 Identify Open Ports

Scan target host to find open ports.

nmap 192.168.1.10

---

### 3 Service Enumeration

Detect running services and versions.

nmap -sV 192.168.1.10

---

### 4 Operating System Detection

Attempt OS fingerprinting.

sudo nmap -O 192.168.1.10

---

### 5 Vulnerability Scanning

Use NSE scripts to identify known vulnerabilities.

nmap --script vuln 192.168.1.10

---

### 6 Save Scan Results

Store scan output for reporting and documentation.

nmap -sV -O 192.168.1.10 -oA network_scan_report


This generates:

network_scan_report.nmap

network_scan_report.xml

network_scan_report.gnmap

---

