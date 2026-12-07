# Phase 01 — VMware ESXi Enterprise Infrastructure Deployment

![Status](https://img.shields.io/badge/Status-Completed-success)
![Technology](https://img.shields.io/badge/Technology-VMware%20ESXi-orange)
![Category](https://img.shields.io/badge/Category-Infrastructure-blue)

## Project Overview

Designed and deployed a virtualized enterprise laboratory
using VMware ESXi to support hands-on cybersecurity,
network engineering, security monitoring, digital
forensics, and threat-hunting investigations.

The infrastructure establishes the foundation for
the DotsonLab Security Operations Center (SOC).

## Project Objectives

- Establish a centralized virtualization platform.
- Deploy multiple virtual operating systems.
- Build an enterprise identity management environment.
- Establish centralized security monitoring.
- Support controlled cybersecurity simulations.
- Provide infrastructure for future forensic investigations.

## Technologies Utilized

| Technology | Purpose |
|---|---|
| VMware ESXi | Bare-metal virtualization |
| Windows Server | Enterprise identity services |
| Windows 11 | Domain endpoint |
| Kali Linux | Authorized security testing |
| Wazuh | Centralized security monitoring |
| Virtual Networking | Virtual machine connectivity |

## Virtual Machine Inventory

| Hostname | Operating System | Function |
|---|---|---|
| DC01 | Windows Server | Domain Controller |
| WIN11-01 | Windows 11 | Domain Workstation |
| WAZUH01 | Linux | SIEM and Security Monitoring |
| Kali Linux | Kali Linux | Security Testing |

## Logical Infrastructure Architecture

```mermaid
flowchart TD
    A["Physical Server"] --> B["VMware ESXi"]
    B --> C["DC01 - Windows Server"]
    B --> D["WIN11-01 - Windows 11"]
    B --> E["WAZUH01 - Wazuh SIEM"]
    B --> F["Kali Linux"]
    C -->|Authentication Services| D
    C -->|Security Telemetry| E
    D -->|Endpoint Telemetry| E
```

## Implementation Methodology

### 1. Hypervisor Administration

- Accessed the VMware ESXi management interface.
- Managed virtual machine resources.
- Configured virtual machine installation media.
- Managed virtual machine deployment and startup.

### 2. Virtual Machine Deployment

- Created dedicated virtual machines for enterprise services.
- Installed Windows Server.
- Installed Windows 11.
- Installed Kali Linux.
- Established a dedicated Wazuh SIEM environment.

### 3. Virtual Networking

- Established network connectivity between virtual systems.
- Validated communication between enterprise endpoints.
- Supported Active Directory and centralized security monitoring.

## Troubleshooting and Problem Resolution

### Kali Linux Boot Failure

**Issue:** Virtual machine reported an operating system
not found error during initial deployment.

**Resolution:** Corrected the installation and boot
configuration, allowing the operating system to
successfully start.

### Windows 11 Installation Compatibility

**Issue:** Virtual TPM availability presented installation
compatibility challenges.

**Resolution:** Configured EFI firmware and Secure Boot
during virtual machine deployment and completed the
Windows 11 installation.

## Technical Accomplishments

- Established a functional multi-system virtualized lab.
- Successfully deployed Windows and Linux operating systems.
- Established infrastructure for enterprise identity services.
- Established infrastructure for centralized SIEM monitoring.
- Resolved virtual machine deployment and boot issues.
- Created a foundation for advanced cybersecurity investigations.

## Skills Demonstrated

- Hypervisor administration
- Virtual machine provisioning
- Infrastructure deployment
- Windows and Linux administration
- Virtual networking
- System troubleshooting
- Enterprise security architecture
- Technical documentation

## Supporting Evidence

Original deployment screenshots and sanitized
configuration evidence will be added to this section.

## Project Outcome

Successfully established the virtualized infrastructure
required to support Active Directory, endpoint monitoring,
security event collection, detection engineering,
threat hunting, and automated incident investigations.

## Next Phase

Windows Server and Active Directory Infrastructure Deployment.

---

Author: De'Angelo Dotson

Project: DotsonLab Enterprise SOC/SIEM Home Lab

Environment: Independent Cybersecurity Laboratory
