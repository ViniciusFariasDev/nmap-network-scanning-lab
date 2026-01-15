# Nmap Network Scanning Lab

This repository documents my hands-on learning experience using **Nmap** for network discovery, port scanning, service detection, and performance tuning.  
The project is based on the TryHackMe room: **"Nmap: The Basics"**.

This lab demonstrates practical knowledge used in cybersecurity, networking, penetration testing, and cloud troubleshooting.

---

## 🎯 Project Objectives

- Discover active hosts on a network
- Perform TCP port scanning
- Identify running services and versions
- Analyze scan performance and timing templates
- Control scan output and formatting
- Understand how Nmap behaves with and without root privileges

---

## 🛠️ Tools & Environment

- **Nmap**
- **Linux Terminal**
- **TryHackMe Virtual Lab**
- **PCAP and scan output files**
- **Optional visualization tools**

---

## 📚 Topics Covered

### 🔍 Host Discovery
- Ping scan (`-sn`)
- ARP discovery on local networks
- ICMP discovery on remote networks
- Target specification using CIDR and ranges

### 🚪 Port Scanning
- TCP SYN Scan (`-sS`)
- TCP Connect Scan (`-sT`)
- Open, closed, filtered port states

### 🧠 Service & Version Detection
- Version detection (`-sV`)
- Service fingerprinting

### ⚡ Timing Templates
- `-T0` paranoid  
- `-T1` sneaky  
- `-T2` polite  
- `-T3` normal  
- `-T4` aggressive  
- `-T5` insane  

### 📤 Output Control
- Normal output
- Verbose output (`-v`)
- Grepable and file output formats

---

## 📂 Repository Structure

