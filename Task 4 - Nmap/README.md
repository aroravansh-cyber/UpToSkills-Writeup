# Nmap Basic Network Scanning – Task 4

## Overview
This task involved performing basic network scanning using Nmap to identify open ports, detect running services, and analyze the publicly visible network surface of `<domain-name>`.

## Objectives
- Identify open TCP ports.
- Detect running services.
- Perform targeted port scanning.
- Execute default Nmap scripts.
- Save scan results for documentation.

## Tools Used
- Kali Linux
- Nmap 7.99
- Oracle VirtualBox

## Commands Executed

### 1. Basic Port Scan
```bash
nmap <domain-name>
```
Scanned the 1000 most common TCP ports.

### 2. Nmap Version Check
```bash
nmap -V
```
Verified the installed Nmap version.

### 3. Specific Port Scan
```bash
nmap -p 80,443 <domain-name>
```
Scanned HTTP and HTTPS ports.

### 4. Service Version Detection
```bash
nmap -sV <domain-name>
```
Attempted to identify services and their versions.

### 5. Save Scan Results
```bash
nmap <domain-name> -oN result.txt
```
Saved scan output in normal text format.

### 6. Default Script Scan
```bash
nmap -sC -p 80,443 <domain-name>
```
Executed Nmap's default NSE scripts against ports 80 and 443.

## Findings

| Port | State | Service | Observation |
|---|---|---|---|
| 80/TCP | Open | HTTP | HTTP response detected |
| 443/TCP | Open | HTTPS | SSL certificate detected |
| 8080/TCP | Open | HTTP-Proxy | Alternate web port |
| 8443/TCP | Open | HTTPS-Alt | Alternate HTTPS port |
| Other scanned ports | Filtered | Unknown | No response received |

## Observations
- The domain was resolved to its associated IP addresses.
- Firewall or proxy protection may limit external visibility.
- The `tcpwrapped` response restricted service identification.
- SSL certificate information was detected during scanning.

## Limitations
- Only the 1000 most common TCP ports were scanned.
- UDP scanning was not performed.
- Origin-server visibility may be restricted by reverse proxies or firewalls.
- Results reflect the scan conditions and may change over time.

## Conclusion
This task provided practical experience with Nmap's basic scanning capabilities, including port discovery, service detection, targeted scanning, NSE scripts, and output saving.

## Key Learning Outcomes
- Understanding TCP port states.
- Performing basic Nmap scans.
- Using service detection options.
- Running default NSE scripts.
- Documenting network reconnaissance findings.

**Task:** Cybersecurity Internship – Task 4  
**Tool:** Nmap  
**Target:** `<domain-name>`  
**Date Completed:** 14 December 2026

*Scans were performed within the assigned scope and authorization.*
