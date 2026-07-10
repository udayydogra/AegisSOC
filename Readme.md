# AegisSOC

> Enterprise-grade Application Security & SOC Home Lab for Attack Simulation, Detection Engineering, Threat Hunting, and Incident Response.

---

# Overview

AegisSOC is a fully self-hosted Security Operations Center (SOC) laboratory designed to emulate the security infrastructure of a modern enterprise environment. The project combines offensive security, defensive monitoring, application security testing, detection engineering, and incident response into a single reproducible environment.

Rather than being a collection of virtual machines, AegisSOC is designed as a complete security ecosystem where attacks can be executed, monitored, detected, investigated, documented, and remediated.

The primary goal of the project is to understand how enterprise security teams operate by building every component from scratch while maintaining production-quality documentation.

---

# Project Goals

- Build a realistic enterprise security laboratory.
- Understand enterprise network architecture.
- Simulate common cyber attacks.
- Detect attacks using IDS/IPS technologies.
- Aggregate logs into a centralized SIEM.
- Develop custom detection rules.
- Perform incident investigations.
- Practice threat hunting.
- Improve defensive security posture through continuous testing.
- Document every attack and mitigation.

---

# Why This Project?

Application Security Engineers do much more than identify vulnerabilities.

A real vulnerability lifecycle typically looks like this:

```text
Developer writes code
        ↓
Security Review
        ↓
Penetration Testing
        ↓
Vulnerability Discovered
        ↓
Detection Rule Created
        ↓
SOC Monitoring
        ↓
Threat Hunting
        ↓
Incident Response
        ↓
Root Cause Analysis
        ↓
Remediation
        ↓
Verification
```

AegisSOC demonstrates practical experience across this entire lifecycle rather than focusing on only offensive or defensive security.

---

# High-Level Architecture

```text
                           Internet
                               │
                    ─────────────────────
                               │
                         pfSense Firewall
                               │
          ┌────────────────────┴────────────────────┐
          │                                         │
   Management Network                       Lab Network
          │                                         │
     Kali Linux VM                        Vulnerable Servers
          │                                         │
  Burp Suite, Nmap,                     DVWA
  Metasploit, ffuf                      Juice Shop
                                        Metasploitable
                                        Custom Labs
          │                                         │
          └────────────────────┬────────────────────┘
                               │
                        Security Onion
               (Zeek • Suricata • Elastic)
                               │
                        Detection Rules
                               │
                          Dashboards
                               │
                     Incident Investigation
```

---

# Core Components

## Hypervisor

Responsible for running the complete virtual infrastructure.

**Technologies**

- VMware Workstation
- VirtualBox
- Proxmox (Future)

---

## Firewall

Acts as the enterprise perimeter firewall.

Responsibilities include:

- Network Segmentation
- NAT
- DHCP
- DNS
- VPN
- Traffic Filtering

**Technology**

- pfSense

---

## Red Team Workstation

Acts as the attacker machine used during assessments.

### Tools

- Burp Suite
- Nmap
- Metasploit
- SQLMap
- Nuclei
- ffuf
- Gobuster
- Hydra
- CrackMapExec
- Wireshark
- BloodHound
- Impacket

---

## Security Onion

The central Security Operations platform.

### Components

- ElasticSearch
- Kibana
- Zeek
- Suricata
- Fleet
- Sigma
- Wazuh (Future)

Responsibilities include:

- Log Aggregation
- Alert Generation
- Network Monitoring
- Packet Analysis
- Threat Hunting

---

## Vulnerable Infrastructure

Attack targets deployed inside the lab.

### Planned Targets

- OWASP Juice Shop
- DVWA
- Metasploitable 2
- Metasploitable 3
- Damn Vulnerable APIs
- Windows 10
- Windows Server
- Active Directory
- Custom Vulnerable Applications

---

## Monitoring Infrastructure

The SOC collects telemetry from every system.

Examples include:

- HTTP Requests
- DNS Queries
- Authentication Events
- Network Connections
- Process Creation
- PowerShell Logs
- File System Activity
- Registry Changes

---

# Attack Simulations

The lab is capable of reproducing a variety of offensive security scenarios.

## Network Attacks

- Port Scanning
- SYN Scans
- UDP Scans
- OS Fingerprinting
- Banner Grabbing

---

## Web Application Attacks

- SQL Injection
- Blind SQL Injection
- Cross-Site Scripting (XSS)
- Stored XSS
- Cross-Site Request Forgery
- Server-Side Request Forgery
- XML External Entity Injection
- File Upload Vulnerabilities
- Authentication Bypass
- IDOR
- JWT Attacks

---

## API Attacks

- Broken Object Level Authorization
- Broken Authentication
- Excessive Data Exposure
- Mass Assignment
- Rate Limit Bypass
- JWT Weaknesses

---

## Infrastructure Attacks

- SMB Enumeration
- Password Spraying
- Kerberoasting
- Pass-the-Hash
- LLMNR Poisoning
- Reverse Shells

---

# Detection Engineering

Every attack performed in the lab is paired with custom detection content.

Examples include:

- Detect SQL Injection
- Detect Nmap Port Scans
- Detect Reverse Shells
- Detect Brute Force Attempts
- Detect Webshell Uploads
- Detect PowerShell Downloads
- Detect Suspicious DNS Activity
- Detect SSRF Indicators
- Detect Credential Stuffing

Each detection includes:

- Detection Logic
- Sigma Rule
- Suricata Rule
- MITRE ATT&CK Mapping
- False Positive Analysis
- Detection Validation

---

# Incident Response Workflow

Every simulated attack follows a structured investigation process.

```text
Attack Execution
        ↓
Alert Generated
        ↓
Initial Investigation
        ↓
Timeline Creation
        ↓
Evidence Collection
        ↓
Indicators of Compromise
        ↓
MITRE ATT&CK Mapping
        ↓
Root Cause Analysis
        ↓
Remediation
        ↓
Lessons Learned
```

---

# Repository Structure

```text
AegisSOC/

├── docs/
│   ├── architecture/
│   ├── attack-scenarios/
│   ├── incident-reports/
│   ├── detection-rules/
│   └── screenshots/
│
├── diagrams/
│
├── infrastructure/
│
├── automation/
│
├── detections/
│
├── scripts/
│
├── pcaps/
│
├── logs/
│
├── sigma/
│
├── suricata/
│
├── tests/
│
├── README.md
└── LICENSE
```

---

# Skills Demonstrated

## Application Security

- Threat Modeling
- OWASP Top 10
- Secure Architecture
- Secure Code Review

## Offensive Security

- Web Application Testing
- API Security Testing
- Network Enumeration
- Exploitation

## Defensive Security

- SIEM Administration
- Detection Engineering
- IDS/IPS Configuration
- Log Analysis
- Threat Hunting

## Infrastructure

- Linux Administration
- Windows Administration
- Networking
- Virtualization
- Docker
- Git
- Technical Documentation

---

# Future Roadmap

Planned enhancements include:

- Kubernetes Security Monitoring
- Cloud Attack Simulations (AWS/GCP/Azure)
- Endpoint Detection & Response (EDR)
- SOAR Automation
- AI-Assisted Threat Hunting
- Malware Analysis Sandbox
- Purple Team Exercises
- Infrastructure as Code Deployment
- Automated Lab Provisioning
- Detection Rule Generator

---

# Learning Outcomes

Upon completion, this project will demonstrate the ability to:

- Build an enterprise-scale security laboratory.
- Understand modern SOC workflows.
- Detect and investigate cyber attacks.
- Develop custom detection content.
- Perform threat hunting.
- Document technical findings professionally.
- Bridge the gap between offensive and defensive security.
- Communicate technical security concepts effectively.

---

# Disclaimer

This project is intended exclusively for educational purposes and authorized security research. All attack simulations are performed within controlled laboratory environments or against systems where explicit permission has been granted. No testing should ever be performed against systems without authorization.
