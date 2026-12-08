# Penetration Testing Report: Footprinting & Network Scanning

## Overview

This project documents practical activities completed during Week 2 of the Networkwalks Cybersecurity & Ethical Hacking Program.

---

## Tools Used

- WHOIS
- WhatWeb
- Nslookup
- Curl
- Wafw00f
- DNSRecon
- Zenmap/Nmap
- ipconfig

---

# Phase 1 - Footprinting & Reconnaissance

Target: **networkwalks.com**

---

## 1. WHOIS Lookup

### Command

```bash
whois networkwalks.com
```

### Findings

- Domain registration details
- Nameservers
- Domain dates
- DNSSEC status

### Evidence

![WHOIS Output](images/whois-output.png)

---

## 2. WhatWeb Fingerprinting

### Command

```bash
whatweb networkwalks.com
```

### Findings

- WordPress detected
- Apache web server
- WordPress Download Manager plugin
- Google Tag Manager

### Evidence

![WhatWeb Output](images/whatweb-output.png)

---

## 3. DNS Resolution

### Command

```bash
nslookup networkwalks.com
```

### Findings

- DNS resolution successful
- Public IP address identified

### Evidence

![Nslookup Output](images/nslookup-output.png)

---

## 4. HTTP Header Enumeration

### Command

```bash
curl -I https://networkwalks.com
```

### Findings

- HTTP response headers
- REST API references
- Security-related headers

### Evidence

![Curl Headers](images/curl-headers.png)

---

## 5. Web Application Firewall Detection

### Command

```bash
wafw00f networkwalks.com
```

### Findings

- ModSecurity WAF identified

### Evidence

![Wafw00f Output](images/wafw00f-output.png)

---

## 6. DNS Enumeration

### Command

```bash
dnsrecon -d networkwalks.com
```

### Findings

- SOA records
- MX records
- SPF records
- SRV records
- Nameserver information

### Evidence

![DNSRecon Output](images/dnsrecon-output.png)

---

# Phase 2 - Network Scanning

## Local Network Discovery

### Network Configuration

```bash
ipconfig
```

- IPv4 Address (redacted)
- Subnet Mask (redacted)
- Default Gateway (redacted)

---

## Host Discovery Scan

### Zenmap Configuration

```bash
nmap -sn <target>/24
```

### Findings

- 256 hosts scanned
- 5 hosts discovered
- Host discovery only
- No port enumeration performed

### Evidence

![Zenmap Results](images/zenmap-results.png)

---

## Network Topology

Topology exported from Zenmap after host discovery.

### Evidence

![Zenmap Topology](images/zenmap-topology.png)

---

# Key Findings

- WordPress CMS identified
- ModSecurity WAF present
- DNS infrastructure exposed
- DNS version information disclosed
- Multiple hosts discovered on local network

---

# Risk Analysis

| Finding | Risk |
|----------|----------|
| Technology fingerprinting ||

---

# Recommendations

1. Minimise technology disclosure.
2. Keep software updated.
3. Review exposed HTTP headers.
4. Audit DNS records regularly.
5. Restrict unnecessary DNS information leakage.
6. Strengthen SPF policies.
7. Tune and monitor the WAF.
8. Scan internal networks regularly.
9. Investigate unknown hosts.
10. Maintain network documentation.

---

# Skills Demonstrated

- OSINT
- Footprinting
- DNS Enumeration
- Web Technology Fingerprinting
- HTTP Analysis
- WAF Detection
- Network Scanning
- Zenmap
- Nmap
- Risk Assessment
- Technical Reporting

---

# Disclaimer

All activities were conducted only against systems owned by me or systems where written permission was granted.

This project is intended strictly for educational and ethical cybersecurity purposes.

---

# Author

**Warona Baji**

Cybersecurity Student | B084 Networkwalks
