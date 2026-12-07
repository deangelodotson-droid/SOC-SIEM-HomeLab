# DotsonLab | Enterprise SOC/SIEM Home Lab

![Status](https://img.shields.io/badge/Project-Active-success)
![SIEM](https://img.shields.io/badge/SIEM-Wazuh-blue)
![VMware](https://img.shields.io/badge/Hypervisor-ESXi-orange)
![Windows](https://img.shields.io/badge/Identity-Active%20Directory-blue)
![Python](https://img.shields.io/badge/Automation-Python-yellow)
![MITRE](https://img.shields.io/badge/Framework-MITRE%20ATT%26CK-red)

## Project Overview

This project documents the design, deployment, and
operation of a virtualized enterprise Security Operations
Center (SOC) laboratory.

The environment provides hands-on experience in
enterprise infrastructure, identity security, centralized
security monitoring, detection engineering, cyber threat
hunting, and automated incident investigation.

## Project Objectives

- Build a virtualized enterprise security environment.
- Deploy centralized security event monitoring.
- Investigate Windows authentication activity.
- Develop custom SIEM detection rules.
- Identify and investigate suspicious behavior.
- Integrate cyber threat intelligence.
- Automate security alert enrichment.
- Implement risk-based incident prioritization.
- Develop practical threat-hunting capabilities.

## Lab Infrastructure

| System | Role | Technology |
|---|---|---|
| ESXi Host | Virtualization | VMware ESXi |
| DC01 | Domain Controller | Windows Server |
| WIN11-01 | Domain Workstation | Windows 11 |
| WAZUH01 | Security Monitoring | Wazuh |
| Kali Linux | Security Testing | Kali Linux |
| Metasploitable 2 | Vulnerable Test System | VirtualBox |

## Logical Architecture

```mermaid
flowchart TD
    A[VMware ESXi] --> B[Windows Server DC01]
    A --> C[Windows 11 Workstation]
    A --> D[Wazuh SIEM]
    A --> E[Kali Linux]
    B -->|Security Events| D
    C -->|Endpoint Telemetry| D
    D --> F[Custom Detection Rules]
    F --> G[Threat Intelligence Enrichment]
    G --> H[MITRE ATT&CK Mapping]
    H --> I[Risk Scoring]
    I --> J[Incident Tracking]
    J --> K[SOC Analyst Investigation]
