# Phase 04 — Wazuh SIEM Deployment and Configuration

![Status](https://img.shields.io/badge/Status-Completed-success)
![SIEM](https://img.shields.io/badge/SIEM-Wazuh-blue)
![Category](https://img.shields.io/badge/Category-SOC%20Operations-red)
![Platform](https://img.shields.io/badge/Platform-Linux-orange)
![Security](https://img.shields.io/badge/Security-Continuous%20Monitoring-green)

## Project Overview

Deployed and configured Wazuh as the centralized
Security Information and Event Management (SIEM)
platform within the DotsonLab enterprise cybersecurity
environment.

The deployment establishes centralized security event
collection, endpoint monitoring, authentication analysis,
custom detection engineering, and incident investigation
capabilities.

Wazuh serves as the primary security monitoring platform
for the DotsonLab Security Operations Center (SOC).

## Project Objectives

- Deploy a centralized SIEM platform.
- Establish security event collection.
- Integrate Windows enterprise endpoints.
- Monitor Active Directory authentication activity.
- Investigate security alerts.
- Develop custom detection capabilities.
- Establish centralized security visibility.
- Support cyber threat-hunting investigations.
- Establish infrastructure for security automation.
- Develop practical SOC analyst experience.

## Technologies Utilized

| Technology | Purpose |
|---|---|
| VMware ESXi | Virtualization infrastructure |
| Wazuh Manager | Security event analysis |
| Wazuh Indexer | Security event indexing and storage |
| Wazuh Dashboard | Security visualization and investigation |
| Wazuh Agent | Endpoint telemetry collection |
| Linux | SIEM server operating system |
| Windows Server | Identity and authentication telemetry |
| Windows 11 | Endpoint security telemetry |
| SSH | Remote system administration |
| Bash | Linux administration |
| JSON | Structured security event data |
| XML | Detection rule configuration |
| jq | Security alert parsing |
| Python | Security automation |

## SIEM Infrastructure

| Component | Configuration |
|---|---|
| Server Hostname | WAZUH01 |
| Environment | SOC-HOMELAB |
| Hypervisor | VMware ESXi |
| SIEM Platform | Wazuh |
| Domain Controller | DC01 |
| Monitored Workstation | WIN11-01 |
| Management Interface | Wazuh Dashboard |
| Remote Administration | SSH |

Sensitive addressing, credentials, and authentication
tokens are excluded from public documentation.

## Logical SIEM Architecture

```mermaid
flowchart TD
    A["DC01 - Domain Controller"] -->|Security Events| D["Wazuh Manager"]
    B["WIN11-01 - Workstation"] -->|Endpoint Telemetry| D
    C["WAZUH01 - Local Events"] --> D
    D --> E["Decoders"]
    E --> F["Detection Rules"]
    F --> G["Security Alerts"]
    G --> H["Filebeat"]
    H --> I["Wazuh Indexer"]
    I --> J["Wazuh Dashboard"]
    J --> K["SOC Analyst / Threat Hunter"]
    G --> L["Python Security Automation"]
    L --> M["Threat Intelligence Enrichment"]
    M --> N["Risk Scoring"]
    N --> O["Incident Tracking"]
```

## Wazuh Component Architecture

### Wazuh Manager

Responsible for centralized security event processing,
rule evaluation, alert generation, and agent management.

### Wazuh Indexer

Provides indexing, storage, and search capabilities
for security alert data.

### Wazuh Dashboard

Provides a centralized interface for security monitoring,
alert investigation, visualization, and endpoint visibility.

### Wazuh Agent

Collects security telemetry from monitored systems
and forwards relevant information to the Wazuh Manager.

## Implementation Methodology

### 1. SIEM Server Provisioning

- Provisioned a dedicated Linux virtual machine.
- Established network connectivity.
- Configured the SIEM server environment.
- Established remote administrative access.

### 2. Wazuh Deployment

- Deployed the Wazuh SIEM environment.
- Established centralized security monitoring.
- Validated access to the Wazuh Dashboard.
- Reviewed Wazuh service functionality.
- Established security alert visibility.

### 3. Endpoint Integration

Integrated enterprise laboratory systems with Wazuh.

Monitored systems included:

- Windows Server domain controller.
- Windows 11 domain workstation.
- Local Wazuh server monitoring.

Validated active monitoring status for the
laboratory systems.

### 4. Security Event Collection

Established centralized visibility into Windows
authentication and security-related events.

Monitoring activities included:

- Failed authentication attempts.
- Kerberos authentication failures.
- Repeated invalid credential attempts.
- Account lockout investigations.
- Endpoint security alert analysis.

### 5. Dashboard Administration

Utilized the Wazuh Dashboard to:

- Review registered endpoints.
- Validate agent connectivity.
- Investigate generated security alerts.
- Filter security events.
- Review event timestamps.
- Examine security event fields.
- Investigate authentication activity.

## SIEM Administration and Validation

The following commands represent administrative
and troubleshooting procedures relevant to the
Wazuh laboratory environment.

### Verify Wazuh Manager Status

```bash
sudo systemctl status wazuh-manager
```

### Verify Wazuh Indexer Status

```bash
sudo systemctl status wazuh-indexer
```

### Verify Wazuh Dashboard Status

```bash
sudo systemctl status wazuh-dashboard
```

### Verify Filebeat Status

```bash
sudo systemctl status filebeat
```

### Review Wazuh Internal Processes

```bash
sudo /var/ossec/bin/wazuh-control status
```

### Review Registered Agents

```bash
sudo /var/ossec/bin/agent_control -l
```

### Validate Detection Rule Configuration

```bash
sudo /var/ossec/bin/wazuh-analysisd -t
```

### Monitor Wazuh Operational Logs

```bash
sudo tail -f /var/ossec/logs/ossec.log
```

### Monitor Security Alerts

```bash
sudo tail -f /var/ossec/logs/alerts/alerts.json
```

## Structured Security Alert Analysis

Wazuh security alerts are available in structured
JSON format, allowing security analysts to extract
relevant information for investigation.

Example alert analysis command:

```bash
sudo tail -n 0 -F /var/ossec/logs/alerts/alerts.json |
jq --unbuffered -c '{
    timestamp,
    rule_id: .rule.id,
    rule_level: .rule.level,
    agent: .agent.name,
    event_id: .data.win.system.eventID,
    description: .rule.description
}'
```

### Relevant Security Alert Fields

| Field | Investigation Value |
|---|---|
| timestamp | Incident timeline reconstruction |
| rule.id | Detection rule identification |
| rule.level | Alert severity |
| rule.description | Detection context |
| agent.name | Monitored asset identification |
| data.win.system.eventID | Windows security event identification |
| data.win.eventdata.ipAddress | Source address investigation |
| data.win.eventdata.targetUserName | Account identification |

Field availability varies depending on the
event source and detection rule.

## Security Monitoring Workflow

```mermaid
flowchart LR
    A["Security Event"] --> B["Event Collection"]
    B --> C["Event Decoding"]
    C --> D["Rule Evaluation"]
    D --> E["Alert Generation"]
    E --> F["Analyst Triage"]
    F --> G["Investigation"]
    G --> H["Incident Documentation"]
```

## Troubleshooting and Problem Resolution

### Agent Registration and Visibility

**Issue:**

Registered endpoint visibility presented challenges
during initial SIEM configuration.

**Investigation:**

- Reviewed endpoint registration.
- Investigated agent connectivity.
- Validated Wazuh service functionality.
- Reviewed endpoint monitoring status.

**Outcome:**

Successfully established active monitoring status
for the laboratory systems.

### Dashboard Authentication

**Issue:**

Administrative access to the Wazuh Dashboard
required credential recovery.

**Outcome:**

Successfully restored dashboard access and
resumed security monitoring operations.

### Security Event Search and Correlation

**Issue:**

Expected source IP addresses were not consistently
visible within security event search results.

**Investigation Considerations:**

- Search time ranges.
- Event field availability.
- Endpoint IP address changes.
- Authentication event sources.
- Agent identity.
- Alert generation criteria.

This investigation established the importance of
validating telemetry availability before drawing
conclusions about security activity.

## Detection Engineering Foundation

The Wazuh deployment established the infrastructure
required for developing custom security detection rules.

Subsequent laboratory work included:

- Custom Windows authentication detection rules.
- Kerberos authentication failure monitoring.
- Repeated authentication failure correlation.
- Brute-force detection.
- MITRE ATT&CK technique mapping.
- Automated security alert enrichment.

Detailed detection rule development is documented
in subsequent project phases.

## MITRE ATT&CK Investigation Opportunities

| Technique | Description | Monitoring Focus |
|---|---|---|
| T1110 | Brute Force | Repeated authentication failures |
| T1078 | Valid Accounts | Suspicious account usage |
| T1059 | Command and Scripting Interpreter | Suspicious execution |
| T1021 | Remote Services | Remote access activity |
| T1098 | Account Manipulation | Identity modifications |
| T1547 | Boot or Logon Autostart Execution | Persistence |

T1110 was subsequently mapped to the laboratory's
custom authentication detection capability.

Other techniques represent future monitoring
and investigation opportunities rather than
confirmed detection coverage.

## Technical Accomplishments

- Successfully deployed a centralized Wazuh SIEM.
- Established centralized security monitoring.
- Integrated Windows enterprise endpoints.
- Validated active endpoint monitoring.
- Established security alert visibility.
- Investigated Windows authentication activity.
- Utilized structured JSON security alert data.
- Developed command-line alert monitoring procedures.
- Resolved endpoint registration challenges.
- Restored administrative dashboard access.
- Established infrastructure for detection engineering.
- Established infrastructure for threat intelligence
  enrichment and security automation.

## Skills Demonstrated

- SIEM deployment and administration
- Security Operations Center operations
- Linux system administration
- Endpoint security monitoring
- Security event analysis
- Windows authentication analysis
- Log management
- JSON data parsing
- Bash scripting
- Security alert investigation
- Network troubleshooting
- Detection engineering fundamentals
- Technical documentation

## Supporting Evidence

Original screenshots and sanitized configuration
evidence will be added when available.

Planned evidence includes:

- Wazuh Dashboard overview.
- Active endpoint monitoring status.
- Wazuh Manager service status.
- Wazuh internal process status.
- Windows authentication security alerts.
- JSON security alert output.
- Detection rule validation results.
- Security event investigation screenshots.

## Project Outcome

Successfully established a centralized SIEM platform
capable of supporting enterprise security monitoring,
authentication analysis, endpoint visibility, custom
detection engineering, and security investigations.

The Wazuh deployment serves as the foundation for
advanced cyber threat hunting, automated threat
intelligence enrichment, risk-based alert prioritization,
and incident management within DotsonLab.

## Future Development

- Advanced Sysmon telemetry integration.
- Expanded behavioral detection rules.
- Network security monitoring.
- Threat intelligence correlation.
- Microsoft Sentinel and KQL integration.
- Automated forensic evidence collection.
- Advanced threat-hunting investigations.
- Security orchestration and automated response.
- Cloud security telemetry.

## Next Phase

Endpoint Security Monitoring and Wazuh Agent Integration.

---

Author: De'Angelo Dotson

Project: DotsonLab Enterprise SOC/SIEM Home Lab

Environment: Independent Cybersecurity Laboratory
