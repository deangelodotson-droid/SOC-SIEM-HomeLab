# Phase 02 — Windows Server and Active Directory Infrastructure

![Status](https://img.shields.io/badge/Status-Completed-success)
![Technology](https://img.shields.io/badge/Technology-Windows%20Server-blue)
![Identity](https://img.shields.io/badge/Identity-Active%20Directory-orange)
![Category](https://img.shields.io/badge/Category-Identity%20Security-red)

## Project Overview

Deployed and configured a Windows Server domain controller
within the DotsonLab VMware ESXi environment to establish
centralized identity management, authentication services,
DNS resolution, and enterprise security monitoring.

This deployment provides the identity infrastructure
necessary for investigating authentication anomalies,
credential abuse, account lockouts, and identity-based
security threats.

## Project Objectives

- Deploy Windows Server within VMware ESXi.
- Configure Active Directory Domain Services.
- Establish an enterprise domain environment.
- Configure DNS services.
- Create domain user accounts.
- Establish centralized authentication.
- Implement account security policies.
- Prepare identity telemetry for SIEM integration.

## Technologies Utilized

| Technology | Purpose |
|---|---|
| VMware ESXi | Virtualization infrastructure |
| Windows Server | Enterprise server operating system |
| Active Directory | Centralized identity management |
| DNS | Domain name resolution |
| Kerberos | Domain authentication |
| Group Policy | Centralized security policies |
| PowerShell | Administration and validation |
| Windows Event Viewer | Security event analysis |
| Wazuh | Centralized security monitoring |

## Domain Infrastructure

| Component | Configuration |
|---|---|
| Domain Controller | DC01 |
| Directory Service | Active Directory Domain Services |
| Authentication | Kerberos |
| Name Resolution | Windows DNS |
| Client Operating System | Windows 11 |
| Security Monitoring | Wazuh SIEM |

Internal addressing and sensitive configuration
details are excluded from public documentation.

## Logical Active Directory Architecture

```mermaid
flowchart TD
    A["VMware ESXi"] --> B["DC01 - Windows Server"]
    B --> C["Active Directory Domain Services"]
    B --> D["DNS Services"]
    C --> E["Domain User Accounts"]
    C --> F["Group Policy"]
    C --> G["Kerberos Authentication"]
    G --> H["Windows 11 Workstation"]
    D --> H
    F --> H
    B -->|Security Events| I["Wazuh SIEM"]
    H -->|Endpoint Telemetry| I
    I --> J["SOC Analyst / Threat Hunter"]
```

## Implementation Methodology

### 1. Windows Server Deployment

- Provisioned a Windows Server virtual machine.
- Completed operating system installation.
- Configured server identity.
- Established network connectivity.
- Prepared the server for domain controller promotion.

### 2. Active Directory Deployment

- Installed Active Directory Domain Services.
- Created a dedicated laboratory domain.
- Promoted Windows Server to a domain controller.
- Established centralized domain authentication.
- Validated Active Directory functionality.

### 3. DNS Configuration

- Established domain-integrated DNS services.
- Investigated domain name resolution failures.
- Validated DNS functionality.
- Verified domain controller discovery.
- Prepared DNS infrastructure for client domain integration.

### 4. Identity and Account Management

Created dedicated laboratory user accounts to support
normal authentication and controlled security testing.

Account management activities included:

- Domain user creation.
- Authentication validation.
- Account security testing.
- Account lockout investigation.
- Monitoring authentication-related security events.

### 5. Account Security Policies

Configured and tested account lockout behavior to
investigate the security implications of repeated
failed authentication attempts.

| Policy | Laboratory Configuration |
|---|---|
| Account Lockout Threshold | 5 failed attempts |
| Account Lockout Duration | 15 minutes |

Validated account lockout behavior through controlled
authentication testing.

## Administrative Validation

The following commands are representative of
Active Directory and DNS validation procedures.

### Domain Controller Information

```powershell
Get-ADDomainController
```

### Active Directory Domain Information

```powershell
Get-ADDomain
```

### Domain User Enumeration

```powershell
Get-ADUser -Filter *
```

### DNS Resolution

```powershell
Resolve-DnsName <lab-domain>
```

### Domain Controller Health

```powershell
dcdiag
```

### Replication Status

```powershell
repadmin /replsummary
```

## Troubleshooting and Problem Resolution

### Domain Name Resolution Failure

**Issue:**

The laboratory domain initially failed DNS resolution.

**Investigation:**

- Reviewed DNS configuration.
- Investigated domain name resolution.
- Validated domain controller functionality.
- Rechecked Active Directory and DNS services.

**Outcome:**

Domain name resolution was restored, allowing
subsequent Windows client domain integration.

## Security Monitoring and Threat Hunting

Active Directory provides valuable identity telemetry
for detecting suspicious authentication activity.

The following Windows security events represent
relevant monitoring opportunities.

| Event ID | Description |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4672 | Special privileges assigned to a new logon |
| 4720 | User account created |
| 4726 | User account deleted |
| 4738 | User account changed |
| 4740 | User account locked out |
| 4768 | Kerberos authentication ticket requested |
| 4769 | Kerberos service ticket requested |
| 4771 | Kerberos pre-authentication failed |
| 4776 | Credential validation attempted |

These events provide a foundation for developing
identity-based threat-hunting investigations.

## MITRE ATT&CK Alignment

| Technique | Description | Monitoring Objective |
|---|---|---|
| T1110 | Brute Force | Repeated authentication failures |
| T1078 | Valid Accounts | Suspicious use of legitimate credentials |
| T1098 | Account Manipulation | Unauthorized account modifications |
| T1136 | Create Account | Suspicious account creation |
| T1558 | Steal or Forge Kerberos Tickets | Abnormal Kerberos activity |

These mappings represent detection and investigation
opportunities. Not every listed technique has been
simulated or validated in this phase.

## Technical Accomplishments

- Successfully deployed a Windows Server domain controller.
- Established centralized identity management.
- Configured Active Directory Domain Services.
- Established functional DNS infrastructure.
- Resolved domain name resolution issues.
- Created laboratory domain user accounts.
- Configured and tested account lockout behavior.
- Established infrastructure for identity-based monitoring.
- Prepared Active Directory for Wazuh SIEM integration.

## Skills Demonstrated

- Windows Server administration
- Active Directory administration
- Enterprise identity management
- DNS configuration and troubleshooting
- Kerberos authentication concepts
- Account security policies
- PowerShell administration
- Security event analysis
- Identity-based threat detection
- Technical documentation

## Supporting Evidence

Original deployment screenshots, administrative
validation results, and sanitized configuration
evidence will be added when available.

## Project Outcome

Successfully established a functional enterprise
identity management environment supporting centralized
authentication, Windows endpoint integration, security
monitoring, and future threat-hunting investigations.

## Next Phase

Windows 11 Enterprise Domain Integration.

---

Author: De'Angelo Dotson

Project: DotsonLab Enterprise SOC/SIEM Home Lab

Environment: Independent Cybersecurity Laboratory
