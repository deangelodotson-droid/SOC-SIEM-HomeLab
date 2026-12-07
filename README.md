# DotsonLab | Enterprise SOC/SIEM Home Lab

![Status](https://img.shields.io/badge/Documentation-Complete-success)
![Development](https://img.shields.io/badge/Development-Ongoing-blue)
![Platform](https://img.shields.io/badge/Platform-VMware%20ESXi-green)
![SIEM](https://img.shields.io/badge/SIEM-Wazuh-blue)
![Language](https://img.shields.io/badge/Language-Python-yellow)
![Framework](https://img.shields.io/badge/Framework-MITRE%20ATT%26CK-red)
![Intelligence](https://img.shields.io/badge/Intelligence-AbuseIPDB-purple)
![Forensics](https://img.shields.io/badge/DFIR-SHA--256-orange)
![Documentation](https://img.shields.io/badge/Documentation-15%20Phases-success)
![Environment](https://img.shields.io/badge/Environment-Home%20Lab-black)

## Project Overview

DotsonLab is an independently designed and implemented
enterprise-style cybersecurity laboratory focused on
Security Operations Center (SOC) engineering, Security
Information and Event Management (SIEM), cyber threat
hunting, detection engineering, security automation,
incident response, and digital forensics.

The environment utilizes VMware ESXi, Windows Server
Active Directory, Windows 11, Kali Linux, and Wazuh
to simulate enterprise infrastructure and centralized
security monitoring.

Custom Python automation extends the SIEM environment
through MITRE ATT&CK classification, threat intelligence
integration, asset enrichment, contextual risk scoring,
automated alert enrichment, and security incident tracking.

This repository documents the complete project across
15 technical phases, from initial infrastructure deployment
to an end-to-end SOC incident investigation.

## Project Highlights

| Capability | Achievement |
|---|---|
| Enterprise Virtualization | VMware ESXi infrastructure |
| Identity Management | Windows Server Active Directory |
| Endpoint Integration | Domain-joined Windows 11 workstation |
| Centralized Monitoring | Wazuh SIEM |
| Detection Engineering | Custom authentication detection rules |
| Threat Hunting | Kerberos authentication investigation |
| Threat Intelligence | AbuseIPDB integration |
| Threat Classification | MITRE ATT&CK T1110 |
| Security Automation | Modular Python framework |
| Risk Assessment | Contextual risk scoring |
| Alert Enrichment | Structured JSONL security records |
| Incident Management | Automated JSON and CSV incident tracking |
| Digital Forensics | SHA-256 integrity verification |
| Incident Reporting | Comprehensive SOC investigation report |
| Technical Documentation | 15 completed project phases |

## Quick Navigation

- [Architecture](#enterprise-security-architecture)
- [Technologies](#technologies-and-tools)
- [Project Documentation](#complete-project-documentation)
- [Validated Results](#validated-technical-results)
- [Security Automation](#security-automation-framework)
- [Incident Case Study](#featured-security-incident)
- [Technical Skills](#technical-skills-demonstrated)
- [Supporting Evidence](#supporting-evidence)
- [Development Roadmap](#future-development-roadmap)
- [About the Author](#about-the-author)

## Enterprise Security Architecture

```mermaid
flowchart TD
    A["VMware ESXi Hypervisor"] --> B["DC01 - Active Directory"]
    A --> C["WIN11-01 - Windows Workstation"]
    A --> D["WAZUH01 - SIEM"]
    A --> E["Kali Linux"]

    C -->|"Kerberos Authentication"| B
    B -->|"Windows Security Events"| D
    C -->|"Endpoint Telemetry"| D

    D --> F["Custom Detection Engineering"]
    F --> G["Rule 100101"]
    G --> H["Python Security Automation"]

    H --> I["MITRE ATT&CK"]
    H --> J["AbuseIPDB"]
    H --> K["Asset Intelligence"]

    I --> L["Contextual Risk Scoring"]
    J --> L
    K --> L

    L --> M["Alert Enrichment"]
    M --> N["JSONL Security Records"]
    N --> O["Incident Management"]

    O --> P["Incident JSON"]
    O --> Q["CSV Incident Register"]

    P --> R["SOC Investigation"]
    Q --> R

    R --> S["Evidence Integrity Workflow"]
    S --> T["Incident Reporting"]
```

The architecture illustrates implemented laboratory
capabilities and the proposed integration of evidence
preservation into incident management.

## Laboratory Infrastructure

| System | Platform | Function |
|---|---|---|
| ESXi Host | VMware ESXi | Virtualization infrastructure |
| DC01 | Windows Server | Active Directory and DNS |
| WIN11-01 | Windows 11 | Domain-joined endpoint |
| WAZUH01 | Linux | SIEM and security automation |
| Kali | Kali Linux | Authorized security testing |

Internal network addressing and sensitive configuration
information have been excluded from public documentation.

## Technologies and Tools

### Infrastructure and Networking

![VMware](https://img.shields.io/badge/VMware-ESXi-607078)
![Windows Server](https://img.shields.io/badge/Windows-Server-0078D6)
![Active Directory](https://img.shields.io/badge/Active-Directory-0078D4)
![Windows 11](https://img.shields.io/badge/Windows-11-0078D4)
![Linux](https://img.shields.io/badge/Linux-FCC624)
![Kali Linux](https://img.shields.io/badge/Kali-Linux-557C94)

### Security Operations

![Wazuh](https://img.shields.io/badge/Wazuh-SIEM-3585F9)
![MITRE](https://img.shields.io/badge/MITRE-ATT%26CK-red)
![AbuseIPDB](https://img.shields.io/badge/AbuseIPDB-Threat%20Intelligence-purple)
![Kerberos](https://img.shields.io/badge/Kerberos-Authentication-orange)

### Security Automation

![Python](https://img.shields.io/badge/Python-3-3776AB)
![Bash](https://img.shields.io/badge/Bash-Scripting-4EAA25)
![JSON](https://img.shields.io/badge/JSON-Data-black)
![JSONL](https://img.shields.io/badge/JSONL-Events-blue)
![CSV](https://img.shields.io/badge/CSV-Incident%20Tracking-green)
![REST API](https://img.shields.io/badge/REST-API-orange)

### Digital Forensics

![SHA256](https://img.shields.io/badge/SHA--256-Integrity-green)
![DFIR](https://img.shields.io/badge/DFIR-Incident%20Response-red)

## Complete Project Documentation

### Stage 1 — Enterprise Infrastructure

| Phase | Project | Status |
|---|---|---|
| 01 | [VMware ESXi Infrastructure Deployment](documentation/01-esxi-deployment.md) | Complete |
| 02 | [Windows Server and Active Directory](documentation/02-active-directory.md) | Complete |
| 03 | [Windows 11 Domain Integration](documentation/03-windows-domain-integration.md) | Complete |

### Stage 2 — Security Monitoring and Detection Engineering

| Phase | Project | Status |
|---|---|---|
| 04 | [Wazuh SIEM Deployment](documentation/04-wazuh-deployment.md) | Complete |
| 05 | [Endpoint Security Monitoring](documentation/05-endpoint-monitoring.md) | Complete |
| 06 | [Custom Detection Engineering](documentation/06-custom-detection-rules.md) | Complete |
| 07 | [Kerberos Brute-Force Investigation](documentation/07-kerberos-brute-force-investigation.md) | Complete |
| 08 | [Wazuh Service Recovery](documentation/08-wazuh-service-recovery.md) | Complete |

### Stage 3 — Threat Intelligence and Security Automation

| Phase | Project | Status |
|---|---|---|
| 09 | [MITRE ATT&CK Integration](documentation/09-mitre-attack-integration.md) | Complete |
| 10 | [Threat Intelligence Integration](documentation/10-threat-intelligence-integration.md) | Complete |
| 11 | [Python Automated Risk Scoring](documentation/11-automated-risk-scoring.md) | Complete |
| 12 | [Automated SOC Alert Enrichment](documentation/12-automated-alert-enrichment.md) | Complete |

### Stage 4 — Incident Response and Digital Forensics

| Phase | Project | Status |
|---|---|---|
| 13 | [Automated Incident Tracking](documentation/13-automated-incident-tracking.md) | Complete |
| 14 | [Digital Evidence Integrity Validation](documentation/14-digital-evidence-integrity.md) | Complete |
| 15 | [End-to-End SOC Incident Investigation](documentation/15-soc-incident-investigation.md) | Complete |

## Validated Technical Results

| Technical Measurement | Result |
|---|---|
| Documentation Phases | 15 |
| Custom Wazuh Detection Rule | 100101 |
| Native Rule Severity | 10 |
| Authentication Correlation Window | 60 Seconds |
| MITRE ATT&CK Technique | T1110 - Brute Force |
| MITRE ATT&CK Tactic | Credential Access |
| Asset Criticality | MEDIUM |
| Detection Confidence | MEDIUM |
| Observed Risk Score | 60 |
| Observed Risk Classification | HIGH |
| Elevated Reputation Test Score | 85 |
| Elevated Test Classification | CRITICAL |
| Reputation Risk Adjustment | +25 Points |
| Observed Incident Priority | P2 |
| Registered Incidents | 1 |
| Account Lockout Test Duration | 15 Minutes |
| SHA-256 Verification | Matching Hashes |

The elevated reputation score was generated through
controlled testing and does not represent a verified
malicious reputation finding for the internal workstation.

## Security Automation Framework

The custom Python security automation framework
extends native SIEM capabilities through modular
security processing functions.

| Module | Responsibility |
|---|---|
| risk_scoring.py | Contextual risk calculation |
| soc_enrichment.py | Automated security alert enrichment |
| mitre_enrichment.py | MITRE ATT&CK classification |
| investigation_recommendations.py | Analyst investigation guidance |
| incident_tracker.py | Centralized incident register maintenance |
| AbuseIPDB Integration | External IP reputation intelligence |
| Asset Enrichment | Internal asset identification |

### Security Processing Workflow

```mermaid
flowchart LR
    A["Wazuh Alert"] --> B["Asset Context"]
    B --> C["MITRE ATT&CK"]
    C --> D["Threat Intelligence"]
    D --> E["Risk Scoring"]
    E --> F["Alert Enrichment"]
    F --> G["Incident Registration"]
    G --> H["Analyst Investigation"]
```

### Risk Scoring Results

| Test Scenario | Risk Score | Classification |
|---|---:|---|
| Baseline Detection | 60 | HIGH |
| Elevated Reputation Test | 85 | CRITICAL |
| Numerical Risk Increase | +25 | 41.7% |

The custom scoring model supports security alert
prioritization rather than calculating a statistical
probability of compromise.

### Asset Criticality Weights

| Classification | Points |
|---|---:|
| LOW | 10 |
| MEDIUM | 20 |
| HIGH | 35 |
| UNKNOWN | 15 |

### Detection Confidence Weights

| Classification | Points |
|---|---:|
| LOW | 5 |
| MEDIUM | 15 |
| HIGH | 25 |
| UNKNOWN | 0 |

These weights represent the custom laboratory risk model,
not official Wazuh or MITRE ATT&CK scoring standards.

## Featured Security Incident

### Kerberos Authentication Failure Investigation

| Incident Attribute | Observed Result |
|---|---|
| Incident ID | INC-20261123-8CF32ED1 |
| Detection Rule | 100101 |
| Source Asset | WIN11-01 |
| Monitored Domain Controller | DC01 |
| Target Account | siemtest |
| MITRE Technique | T1110 - Brute Force |
| Risk Score | 60 |
| Risk Classification | HIGH |
| Incident Priority | P2 |
| Recorded Incident Status | OPEN |
| Investigation Context | Authorized Security Testing |

### Investigation Outcome

The laboratory successfully demonstrated the progression
from authentication failure detection to automated
security alert enrichment, contextual risk assessment,
and structured incident registration.

No unauthorized account compromise was established.

The incident remained OPEN in the observed register.
Formal incident closure was not performed.

**Read the complete investigation:**

[End-to-End SOC Incident Investigation Report](documentation/15-soc-incident-investigation.md)

## Digital Forensics and Evidence Integrity

SHA-256 cryptographic hash verification was successfully
performed during laboratory testing.

Matching hash values demonstrated consistency between
the data included in the integrity verification test.

The project also documents recommended procedures for:

- Digital evidence preservation.
- Evidence acquisition.
- Cryptographic hash manifests.
- Working-copy verification.
- Chain of custody documentation.
- Evidence handling and storage.
- Forensic investigation reporting.

Formal chain of custody and automated evidence collection
remain future development objectives.

[View Digital Evidence Integrity Documentation](documentation/14-digital-evidence-integrity.md)

## Technical Troubleshooting Experience

| Challenge | Outcome |
|---|---|
| Kali Linux virtual machine boot failure | Resolved |
| Active Directory DNS resolution | Resolved |
| Windows 11 virtual machine requirements | Addressed |
| Windows domain integration | Validated |
| Wazuh agent registration | Resolved |
| Custom XML detection rule error | Corrected |
| Wazuh manager startup timeout | Services restored |
| Wazuh API authentication issue | Access restored |
| Python syntax error | Corrected |
| Dynamic workstation IP addressing | Further investigation required |

The definitive root cause of the Wazuh manager startup
failure was not independently established.

## Technical Skills Demonstrated

### Cyber Threat Hunting

- Authentication threat investigation.
- MITRE ATT&CK classification.
- Credential access analysis.
- Threat intelligence enrichment.
- Asset correlation.
- Security event analysis.

### Security Operations

- SIEM deployment and administration.
- Endpoint security monitoring.
- Security alert triage.
- Detection engineering.
- Incident prioritization.
- Incident management.
- SOC investigation reporting.

### Security Automation

- Python programming.
- REST API integration.
- JSON and JSONL processing.
- CSV data management.
- Contextual risk assessment.
- Modular security software development.
- Automated investigation recommendations.
- Foundational SOAR-style workflows.

### Digital Forensics and Incident Response

- SHA-256 integrity verification.
- Digital evidence preservation concepts.
- Chain of custody principles.
- Authentication evidence analysis.
- Incident documentation.
- Investigation methodology.

### Network Engineering and Infrastructure

- VMware ESXi administration.
- Windows Server administration.
- Active Directory deployment.
- DNS troubleshooting.
- Windows domain integration.
- Linux administration.
- Network addressing.
- Kerberos authentication.

## Repository Structure

```text
SOC-SIEM-HomeLab/
├── README.md
└── documentation/
    ├── 01-esxi-deployment.md
    ├── 02-active-directory.md
    ├── 03-windows-domain-integration.md
    ├── 04-wazuh-deployment.md
    ├── 05-endpoint-monitoring.md
    ├── 06-custom-detection-rules.md
    ├── 07-kerberos-brute-force-investigation.md
    ├── 08-wazuh-service-recovery.md
    ├── 09-mitre-attack-integration.md
    ├── 10-threat-intelligence-integration.md
    ├── 11-automated-risk-scoring.md
    ├── 12-automated-alert-enrichment.md
    ├── 13-automated-incident-tracking.md
    ├── 14-digital-evidence-integrity.md
    └── 15-soc-incident-investigation.md
```

## Supporting Evidence

Supporting evidence will be added following retrieval,
review, and sanitization.

| Evidence Category | Publication Status |
|---|---|
| VMware ESXi Screenshots | Pending |
| Active Directory Screenshots | Pending |
| Windows Domain Integration | Pending |
| Wazuh Dashboard Screenshots | Pending |
| Custom Detection Rule Configuration | Pending |
| Authentication Detection Records | Pending |
| MITRE ATT&CK Enrichment Output | Pending |
| Threat Intelligence Output | Pending |
| Original Python Source Code | Pending |
| Risk-Scoring Validation | Pending |
| Enriched JSONL Records | Pending |
| Incident JSON Records | Pending |
| Incident Register CSV | Pending |
| SHA-256 Verification Output | Pending |
| Technical Documentation | Complete |

Reconstructed examples within the documentation are
identified separately from original laboratory evidence.

## Future Development Roadmap

### Security Automation

- [ ] Publish sanitized Python source code.
- [ ] Implement automated regression testing.
- [ ] Validate continuous unattended processing.
- [ ] Implement automated alert deduplication.
- [ ] Integrate dynamic asset inventory.
- [ ] Develop automation health monitoring.

### Threat Hunting

- [ ] Expand MITRE ATT&CK detection coverage.
- [ ] Integrate additional threat intelligence providers.
- [ ] Develop advanced authentication investigations.
- [ ] Integrate network security telemetry.
- [ ] Develop threat-hunting playbooks.

### Incident Response

- [ ] Implement incident lifecycle management.
- [ ] Develop analyst assignment workflows.
- [ ] Implement incident correlation.
- [ ] Develop escalation and closure procedures.
- [ ] Integrate external case management platforms.
- [ ] Develop analyst-approved response playbooks.

### Digital Forensics

- [ ] Automate evidence collection.
- [ ] Implement automated SHA-256 manifests.
- [ ] Develop formal chain of custody records.
- [ ] Integrate forensic investigation workflows.
- [ ] Develop a centralized evidence repository.

### Enterprise Security Expansion

- [ ] FortiGate firewall telemetry integration.
- [ ] Cisco network infrastructure monitoring.
- [ ] Network segmentation and VLAN security.
- [ ] Microsoft Sentinel integration.
- [ ] Security orchestration platform integration.
- [ ] SOC performance metrics and dashboards.

## Project Status

| Component | Status |
|---|---|
| Enterprise Laboratory Infrastructure | Implemented |
| Centralized Security Monitoring | Implemented |
| Custom Detection Engineering | Validated |
| Threat Intelligence Integration | Implemented |
| Security Automation Framework | Validated |
| Incident Registration | Validated |
| SHA-256 Integrity Verification | Validated |
| Technical Documentation | 15 of 15 Complete |
| Supporting Evidence Publication | Pending |
| Source Code Publication | Pending |
| Advanced Laboratory Development | Ongoing |

## Related Portfolio Projects

- [Cybersecurity Portfolio](https://github.com/deangelodotson-droid/Cybersecurity-Portfolio)
- SOC Automation - Planned
- Network Engineering Labs - Planned
- Enterprise Home Lab - Planned
- Cyber Threat Hunting - Planned
- Incident Response - Planned
- Digital Forensics - Planned
- CTF Writeups - Planned
- Bug Bounty Research - Planned

## Education and Technical Training

**NGT Academy**

| Program | Status |
|---|---|
| Cybersecurity Program | Completed July 2024 |
| Full Stack Network Associate | Completed March 2024 |
| Full Stack Network Professional | In Progress |
| CompTIA Security+ Coursework | Completed |
| CompTIA Network+ Coursework | Completed |

Coursework completion does not represent certification
exam completion.

Additional hands-on digital forensic training included
disk imaging, memory analysis, deleted file recovery,
filesystem examination, and network packet analysis.

## Ethical Use and Disclaimer

All documented security testing was conducted within
an authorized independent cybersecurity laboratory.

This repository is intended for educational purposes,
professional development, defensive cybersecurity
research, and technical portfolio demonstration.

The project represents hands-on laboratory experience
rather than production enterprise employment.

Sensitive network information, credentials, API keys,
and confidential security data are excluded from
public documentation.

## About the Author

### De'Angelo Dotson

Cybersecurity | Network Engineering | Cyber Threat Hunting |
Security Operations | Digital Forensics | Security Automation

Professional interests include:

- Cyber Threat Hunting
- SOC and SIEM Engineering
- Digital Forensics
- Incident Response
- Network Engineering
- Cybersecurity Consulting
- Security Automation
- Bug Bounty Research

### Professional Links

[![LinkedIn](https://img.shields.io/badge/LinkedIn-DeAngelo%20Dotson-0077B5)](https://www.linkedin.com/in/deangelodotson/)

[![GitHub](https://img.shields.io/badge/GitHub-deangelodotson--droid-black)](https://github.com/deangelodotson-droid)

[![Portfolio](https://img.shields.io/badge/Portfolio-Cybersecurity-blue)](https://github.com/deangelodotson-droid/Cybersecurity-Portfolio)

---

**DotsonLab Enterprise SOC/SIEM Home Lab**

Designed, implemented, tested, and documented by De'Angelo Dotson.

**15 Technical Phases | Documentation Complete | Development Ongoing**
