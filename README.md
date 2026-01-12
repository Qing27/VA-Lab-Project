# Vulnerability Assessment Lab

## 📘 Overview
This repository showcases a hands-on Vulnerability Assessment (VA) conducted in a controlled lab environment. The purpose is to simulate a real-world enterprise VA engagement — discovering, validating, and documenting vulnerabilities across multiple systems using industry-standard tools.

## 🎯 Objectives
- Perform network discovery and port scanning
- Enumerate services and identify potential weaknesses
- Conduct vulnerability scans using automated tools
- Validate findings manually
- Produce professional-style reports with remediation guidance

## 🧰 Tools Used
This project demonstrates the use of the following tools (installation and usage covered below):
- **Nmap** – Network scanning and service enumeration  
- **OpenVAS** / **Greenbone Vulnerability Manager** – Vulnerability scanning  
- **Nessus** (optional) – Enterprise VA tool  
- **Bash / Python scripts** – Automated scanning/report generation  
- **Metasploit Framework** (optional) – Exploitation validation

## 🧪 Lab Setup (Step-by-Step)
1. **Prepare VMs**
   - Kali Linux (attacker VM)
   - Target VMs:
     - Windows Server (with services installed)
     - Linux VM (Ubuntu)
     - Metasploitable2 (if available)

2. **Network Configuration**
   - Use NAT or host-only network to isolate the lab
   - Assign static IPs for consistent scanning

3. **Tool Setup**
   - Update and install tools on Kali:
     ```bash
     sudo apt update && sudo apt install nmap openvas
     sudo gvm-setup
     ```
   - Access OpenVAS via browser (https://127.0.0.1:9392)

## 🔎 Assessment Methodology

### 1) Discovery & Enumeration
```bash
# Identify live systems
nmap -sn 192.168.56.0/24

# Detailed host scan
nmap -sC -sV -oN ScanReports/host_scan.txt 192.168.56.101
