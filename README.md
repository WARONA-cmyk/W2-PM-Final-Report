# Penetration Testing Report: Footprinting & Network Scanning

## Overview

This repository documents practical activities completed during Week 2 of the Networkwalks Cybersecurity & Ethical Hacking Program, covering the first two phases of a penetration test:

- Reconnaissance (Footprinting)
- Network Scanning

All activities were conducted against authorised targets or personally owned systems for educational purposes.

---

## Project Information

| Item | Details |
|--------|----------|
| Program | Networkwalks Cybersecurity & Ethical Hacking |
| Module | W2-PM-FINAL |
| Author | Warona Baji |
| Focus Areas | Footprinting & Network Scanning |
| Status | Completed |

---

## Full Report

📄 Download the complete report:

[Zenmap_Report.pdf](Zenmap_Report.pdf)

---

## Tools Used

| Tool | Purpose |
|--------|----------|
| WHOIS | Domain registration information gathering |
| WhatWeb | Web technology fingerprinting |
| Nslookup | DNS resolution |
| Curl | HTTP header analysis |
| Wafw00f | Web Application Firewall detection |
| DNSRecon | DNS enumeration |
| Zenmap / Nmap | Network discovery and host scanning |
| ipconfig | Local network identification |
| tee | Output logging |

---

# Phase 1: Footprinting & Reconnaissance

**Target:** `networkwalks.com`

The objective of this phase was to collect publicly available information about the target domain and identify technologies, DNS infrastructure, and security controls.

---

## 1. WHOIS Lookup

### Command

```bash
whois networkwalks.com
```

### Findings

- Domain registration details identified
- Registrar information collected
- Nameservers discovered
- DNSSEC status reviewed

### Evidence

![WHOIS Output](whois.png)

---

## 2. WhatWeb Fingerprinting

### Command

```bash
whatweb networkwalks.com
```

### Findings

- WordPress CMS detected
- Apache web server identified
- Plugin information disclosed
- Frontend technologies enumerated

### Evidence

![WhatWeb Output](whatweb.png)

---

## 3. DNS Resolution

### Command

```bash
nslookup networkwalks.com
```

### Findings

- Domain successfully resolved
- IP address identified
- DNS responses validated

### Evidence

![Nslookup Output](nslookup.png)

---

## 4. HTTP Header Enumeration

### Command

```bash
curl -I https://networkwalks.com
```

### Findings

- HTTP response headers analysed
- WordPress REST API references discovered
- Security-related headers reviewed

### Evidence

![Curl HTTP Headers](curl.png)

---

## 5. Web Application Firewall Detection

### Command

```bash
wafw00f networkwalks.com
```

### Findings

- ModSecurity (SpiderLabs) WAF detected
- Security controls identified

### Evidence

![Wafw00f Output](wafw00f.png)

---

## 6. DNS Enumeration

### Command

```bash
dnsrecon -d networkwalks.com
```

### Findings

- SOA records identified
- NS records enumerated
- MX records discovered
- SPF information collected
- Additional DNS records analysed

### Evidence

![DNSRecon Output](dnsrecon.png)

---

# Phase 2: Network Scanning

The objective of this phase was to identify active hosts on a locally owned network and visualise network topology.

---

## Local Network Configuration

### Command

```bash
ipconfig
```

### Information Gathered

- IPv4 Address
- Subnet Mask
- Default Gateway

> Private network information has been redacted before publication.

---

## Host Discovery Scan

### Zenmap Configuration

```bash
nmap -sn <target>/24
```

### Results

- 256 IP addresses scanned
- 5 hosts discovered
- Host discovery completed successfully
- No port enumeration was performed

### Evidence

![Zenmap Scan Results](zenmap_results.png)

---

## Network Topology

The network topology was exported using Zenmap and provides a visual representation of discovered hosts within the local network.

### Evidence

![Zenmap Topology](zenmap_topology.png)

---

# Key Findings

## Reconnaissance

- WordPress CMS identified
- Apache web server detected
- DNS infrastructure enumerated
- HTTP response headers analysed
- ModSecurity WAF identified

## Network Scanning

- Five active hosts discovered
- Local network successfully mapped
- Network topology generated
- Device discovery completed

---

# Risk Analysis

| Finding | Risk Level |
|----------|-----------|
| Web technology information exposed | Medium |
| DNS infrastructure exposure | Medium |
| HTTP information disclosure | Low |
| WAF identification | Low |
| Server IP disclosure | Low |
| Multiple live hosts identified and do not represent confirmed vulnerabilities.

---

# Recommendations

1. Reduce unnecessary technology disclosure.
2. Keep web applications and plugins updated.
3. Review HTTP response headers regularly.
4. Audit DNS records periodically.
5. Restrict unnecessary infrastructure information exposure.
6. Strengthen SPF configuration.
7. Maintain and monitor WAF configurations.
8. Perform regular internal network scanning.
9. Investigate unknown devices.
10. Maintain accurate network documentation.

---

# Skills Demonstrated

- Open Source Intelligence (OSINT)
- Footprinting
- DNS Enumeration
- Web Technology Fingerprinting
- HTTP Analysis
- WAF Detection
- Network Discovery
- Zenmap
- Nmap
- Risk Assessment
- Technical Documentation
- Security Reporting

---

# Disclaimer

This project was conducted strictly within an authorised scope for educational and cybersecurity training purposes.

No exploitation activities were performed. All testing was conducted against systems owned by the author or systems for which permission had been granted.

---

# Author

**Warona Baji**

Cybersecurity & Ethical Hacking Student

Networkwalks Program - Week 2
