# Task 3: Reconnaissance

**Internship:** UptoSkills Cybersecurity Internship 2026  
**Date:** 07-12-2026 to 11-12-2026  
**Target:** UptoSkills Website  
**OS:** Kali Linux 2025.1

## 1. AIM
To perform passive reconnaissance and gather publicly available information about the target website, its domain, subdomains, technologies and security configuration.

## 2. TOOLS USED
- Kali Linux Terminal
- NSLookup
- Shodan
- Censys
- Google Dorking
- Wappalyzer
- Netcraft
- WhatWeb
- DNSDumpster
- C99 Subdomain Finder
- SSL Labs
- Security Headers
- Wayback Machine

## 3. TASK PERFORMED

**3.1 Social Media Reconnaissance**
Collected publicly available information about UptoSkills through LinkedIn, Instagram, X and GitHub.

**3.2 DNS Enumeration**
Used NSLookup to identify DNS records, IP addresses, mail servers and name servers.

Command:
`nslookup <DOMAIN_NAME>`

**3.3 Shodan and Censys**
Used Shodan and Censys to examine publicly indexed hosts, exposed services and certificates.

**3.4 Google Dorking**
Used Google search operators to identify indexed pages, publicly available documents and subdomains.

**3.5 Technology Identification**
Used Wappalyzer, Netcraft and WhatWeb to identify website technologies, hosting information and security headers.

Command:
`whatweb <DOMAIN_NAME>`

**3.6 Subdomain Discovery**
Used DNSDumpster and C99 Subdomain Finder to identify publicly discoverable subdomains.

**3.7 URL Extraction**
Used an online Link Extractor to identify publicly available website links.

**3.8 Network Testing**
Performed basic ping and packet-size tests to observe network responses.

**3.9 SSL/TLS Analysis**
Used SSL Labs to examine HTTPS configuration, certificates and supported TLS protocols.

**3.10 Security Headers Analysis**
Used Security Headers to review HTTP security headers and identify possible configuration improvements.

**3.11 Historical Website Analysis**
Used the Wayback Machine to examine archived versions of the website.

## 4. RESULT
Successfully performed passive reconnaissance and collected publicly available information about the target website, including DNS records, subdomains, technologies, hosting details and security configurations.

## 5. LEARNING OUTCOMES
- Understanding passive reconnaissance.
- DNS enumeration and subdomain discovery.
- Using OSINT tools.
- Identifying website technologies.
- Understanding SSL/TLS and HTTP security headers.
- Analyzing publicly available information.

## 6. REFERENCES
- [Shodan](https://www.shodan.io/)
- [Censys](https://search.censys.io/)
- [DNSDumpster](https://dnsdumpster.com/)
- [Wappalyzer](https://www.wappalyzer.com/)
- [Netcraft](https://www.netcraft.com/)
- [SSL Labs](https://www.ssllabs.com/ssltest/)
- [Security Headers](https://securityheaders.com/)
- [Wayback Machine](https://web.archive.org/)
- [WhatWeb](https://github.com/urbanadventurer/WhatWeb)
