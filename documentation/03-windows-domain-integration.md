# Phase 03 — Windows 11 Enterprise Domain Integration

![Status](https://img.shields.io/badge/Status-Completed-success)
![Technology](https://img.shields.io/badge/Technology-Windows%2011-blue)
![Identity](https://img.shields.io/badge/Identity-Active%20Directory-orange)
![Category](https://img.shields.io/badge/Category-Endpoint%20Security-red)

## Project Overview

Deployed and configured a Windows 11 virtual workstation
within the DotsonLab VMware ESXi environment.

The workstation was successfully integrated into the
Active Directory domain to establish centralized
authentication, domain-based identity management,
endpoint security monitoring, and controlled
cybersecurity investigations.

This endpoint serves as a monitored enterprise
workstation within the DotsonLab SOC environment.

## Project Objectives

- Deploy a Windows 11 virtual workstation.
- Resolve virtual machine installation challenges.
- Establish network connectivity.
- Configure domain DNS resolution.
- Join the workstation to Active Directory.
- Validate domain user authentication.
- Test account security policies.
- Prepare the endpoint for centralized SIEM monitoring.
- Establish a platform for threat-hunting investigations.

## Technologies Utilized

| Technology | Purpose |
|---|---|
| VMware ESXi | Virtualization infrastructure |
| Windows 11 | Enterprise workstation |
| Windows Server | Domain controller |
| Active Directory | Centralized identity management |
| DNS | Domain name resolution |
| Kerberos | Domain authentication |
| Group Policy | Centralized security policies |
| PowerShell | System administration |
| Windows Event Viewer | Endpoint event analysis |
| Wazuh | Centralized security monitoring |

## Endpoint Configuration

| Component | Configuration |
|---|---|
| Hostname | WIN11-01 |
| Operating System | Windows 11 |
| Hypervisor | VMware ESXi |
| Firmware | EFI |
| Secure Boot | Enabled during deployment |
| Domain Membership | Active Directory |
| Authentication | Domain-based |
| Security Monitoring | Wazuh Agent |
| Environment | SOC-HOMELAB |
| Asset Criticality | Medium |

Internal IP addresses and domain details are excluded
from this public documentation.

Asset criticality represents the laboratory's
custom risk-scoring classification.

## Logical Endpoint Architecture

```mermaid
flowchart TD
    A["VMware ESXi"] --> B["WIN11-01 - Windows 11"]
    A --> C["DC01 - Domain Controller"]
    A --> D["WAZUH01 - SIEM"]
    C -->|DNS Resolution| B
    B -->|Authentication Requests| C
    C -->|Domain Policies| B
    B --> E["Windows Security Events"]
    E --> F["Wazuh Agent"]
    F -->|Endpoint Telemetry| D
    C -->|Authentication Telemetry| D
    D --> G["Detection Engineering"]
    G --> H["SOC Analyst / Threat Hunter"]
```

## Implementation Methodology

### 1. Virtual Machine Provisioning

- Created a dedicated Windows 11 virtual machine.
- Configured virtual hardware resources.
- Attached operating system installation media.
- Configured EFI firmware and Secure Boot.
- Completed Windows 11 installation.

### 2. Endpoint Network Configuration

- Established workstation network connectivity.
- Configured DNS settings for domain communication.
- Validated communication with the domain controller.
- Verified domain name resolution.
- Prepared the workstation for Active Directory integration.

### 3. Active Directory Domain Integration

- Configured the workstation hostname.
- Joined the workstation to the laboratory domain.
- Restarted the endpoint following domain integration.
- Validated domain membership.
- Successfully authenticated using a domain user account.

### 4. Domain Authentication Testing

Dedicated laboratory accounts were used to validate
centralized authentication and account security behavior.

Testing activities included:

- Successful domain user authentication.
- Failed authentication attempts.
- Repeated invalid password attempts.
- Account lockout validation.
- Account lockout expiration.
- Security event investigation.

### 5. Endpoint Security Monitoring

Integrated the Windows workstation with Wazuh to
support centralized endpoint security monitoring.

The endpoint provides a platform for investigating:

- Authentication activity.
- Failed logon attempts.
- Account lockouts.
- Endpoint security events.
- Suspicious user activity.
- Potential credential abuse.

## Administrative Validation

The following commands represent useful endpoint
configuration and validation procedures.

### Verify Workstation Hostname

```powershell
hostname
```

### Review Network Configuration

```powershell
ipconfig /all
```

### Verify Domain Membership

```powershell
Get-CimInstance Win32_ComputerSystem |
Select-Object Name, Domain, PartOfDomain
```

### Verify Current User Identity

```powershell
whoami
```

### Validate Domain Controller Discovery

```powershell
nltest /dsgetdc:<lab-domain>
```

### Validate Domain Trust Relationship

```powershell
Test-ComputerSecureChannel -Verbose
```

### Review Applied Group Policies

```powershell
gpresult /r
```

### Verify Kerberos Tickets

```powershell
klist
```

## Troubleshooting and Problem Resolution

### Windows 11 Virtual Hardware Compatibility

**Issue:**

Virtual TPM availability presented compatibility
challenges during Windows 11 deployment.

**Investigation:**

- Reviewed virtual machine hardware settings.
- Evaluated firmware configuration.
- Configured EFI firmware.
- Enabled Secure Boot.

**Outcome:**

Successfully completed Windows 11 installation.

EFI and Secure Boot configuration are documented
as deployment activities, not as replacements
for TPM requirements.

### Windows Account Configuration

**Issue:**

Windows account setup presented challenges when
preparing the workstation for enterprise authentication.

**Outcome:**

Successfully integrated the workstation into
Active Directory and authenticated using a
laboratory domain account.

### Endpoint IP Address Changes

**Issue:**

The workstation's IP address changed during
subsequent laboratory operations.

**Security Implications:**

- Asset identification accuracy.
- SIEM search results.
- Source IP correlation.
- Threat intelligence enrichment.
- Incident attribution.
- Risk-scoring accuracy.

**Investigation Considerations:**

- Verify current endpoint addressing.
- Review DHCP assignments.
- Correlate hostname and agent identity.
- Update asset inventory records.
- Avoid relying exclusively on IP addresses
  for endpoint identification.

The impact of the address change on subsequent
SIEM detection remained under investigation.

## Windows Security Event Monitoring

| Event ID | Description | Investigation Value |
|---|---|---|
| 4624 | Successful logon | Authentication baseline |
| 4625 | Failed logon | Credential abuse detection |
| 4634 | Account logged off | Session tracking |
| 4648 | Explicit credential logon | Credential usage analysis |
| 4672 | Special privileges assigned | Privileged logon monitoring |
| 4688 | Process creation | Execution analysis |
| 4740 | Account locked out | Account lockout investigation |
| 4771 | Kerberos pre-authentication failed | Authentication failure analysis |

Events 4740 and 4771 are particularly relevant
to domain controller monitoring.

Process creation visibility depends on the
appropriate Windows audit policy being enabled.

The listed events represent investigation
opportunities and are not all confirmed as
collected during this deployment phase.

## MITRE ATT&CK Alignment

| Technique | Description | Investigation Objective |
|---|---|---|
| T1110 | Brute Force | Repeated authentication failures |
| T1078 | Valid Accounts | Suspicious account usage |
| T1059.001 | PowerShell | Suspicious script execution |
| T1021.001 | Remote Desktop Protocol | Remote access activity |
| T1547.001 | Registry Run Keys / Startup Folder | Persistence investigation |

These techniques represent current and future
threat-hunting opportunities. Not every technique
has been simulated or validated.

## Technical Accomplishments

- Successfully deployed a Windows 11 virtual workstation.
- Resolved virtual machine installation challenges.
- Established enterprise endpoint connectivity.
- Successfully joined the Active Directory domain.
- Validated domain-based authentication.
- Tested account lockout behavior.
- Integrated the endpoint with Wazuh SIEM.
- Established endpoint security monitoring capabilities.
- Identified asset correlation challenges associated
  with changing IP addresses.
- Established a platform for future threat investigations.

## Skills Demonstrated

- Windows endpoint administration
- VMware ESXi administration
- Active Directory domain integration
- Enterprise authentication
- DNS configuration
- Network troubleshooting
- PowerShell administration
- Endpoint security monitoring
- Windows security event analysis
- Identity security
- Asset management
- Technical documentation

## Supporting Evidence

Original screenshots and sanitized validation
results will be added when available.

Planned evidence includes:

- Windows 11 virtual machine configuration.
- Successful Windows installation.
- Active Directory domain membership.
- Domain user authentication.
- Network configuration validation.
- Account lockout testing.
- Wazuh agent registration.
- Endpoint security events.

## Project Outcome

Successfully established a domain-integrated
Windows 11 enterprise workstation capable of
supporting centralized authentication, endpoint
security monitoring, controlled security testing,
and threat-hunting investigations.

## Future Development

- Sysmon endpoint telemetry.
- Advanced PowerShell monitoring.
- Process execution analysis.
- Endpoint persistence detection.
- Lateral movement investigations.
- Memory forensics using Volatility.
- File-system investigations using Autopsy.
- Network traffic analysis using Wireshark.
- Endpoint forensic timeline reconstruction.

## Next Phase

Wazuh SIEM Deployment and Configuration.

---

Author: De'Angelo Dotson

Project: DotsonLab Enterprise SOC/SIEM Home Lab

Environment: Independent Cybersecurity Laboratory
