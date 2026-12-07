# Phase 07 — Kerberos Brute-Force Threat-Hunting Investigation

![Status](https://img.shields.io/badge/Detection-Validated-success)
![Investigation](https://img.shields.io/badge/Investigation-Lab%20Case%20Study-blue)
![MITRE](https://img.shields.io/badge/MITRE-T1110-red)
![Tactic](https://img.shields.io/badge/Tactic-Credential%20Access-orange)
![Risk](https://img.shields.io/badge/Risk-HIGH-red)
![Priority](https://img.shields.io/badge/Priority-P2-orange)
![SIEM](https://img.shields.io/badge/SIEM-Wazuh-blue)

## Executive Summary

Conducted a controlled authentication security investigation
within the DotsonLab enterprise SOC environment to evaluate
the detection of repeated Kerberos authentication failures
and potential credential abuse.

The investigation utilized Windows Active Directory
authentication telemetry, Wazuh SIEM, custom detection
rules, structured JSON alert analysis, MITRE ATT&CK
classification, and Python-based security automation.

Custom Wazuh detection rule 100101 successfully identified
repeated authentication failures during controlled testing.

Subsequent automated enrichment classified the detection
under MITRE ATT&CK technique T1110 — Brute Force and
assigned a risk score of 60, a HIGH risk classification,
and a P2 incident priority.

The activity was generated through authorized laboratory
testing and does not represent a confirmed unauthorized
compromise.

## Investigation Overview

| Attribute | Details |
|---|---|
| Investigation Type | Hypothesis-Driven Threat Hunting |
| Threat Category | Credential Abuse |
| Detection Platform | Wazuh SIEM |
| Custom Detection Rule | 100101 |
| Rule Severity | 10 |
| Correlation Window | 60 Seconds |
| MITRE Technique | T1110 — Brute Force |
| MITRE Tactic | Credential Access |
| Target Account | siemtest |
| Domain Controller | DC01 |
| Source Workstation | WIN11-01 |
| Risk Score | 60 |
| Risk Classification | HIGH |
| Incident Priority | P2 |
| Environment | SOC-HOMELAB |
| Activity Classification | Authorized Security Testing |

Risk classification and incident priority reflect
the custom DotsonLab scoring methodology rather
than a confirmed malicious incident.

## Project Objectives

- Develop a hypothesis-driven threat-hunting investigation.
- Analyze Windows authentication telemetry.
- Identify repeated Kerberos authentication failures.
- Investigate potential credential abuse.
- Validate custom Wazuh detection capabilities.
- Correlate account lockout activity.
- Identify affected accounts and source systems.
- Map observed behavior to MITRE ATT&CK.
- Evaluate automated threat intelligence enrichment.
- Assess security risk and incident priority.
- Develop repeatable investigation procedures.
- Document findings and detection limitations.

## Threat-Hunting Hypothesis

Repeated Kerberos authentication failures originating
from an endpoint within a short period may indicate
an attempt to obtain unauthorized access through
password guessing or brute-force activity.

If authentication failures exceed normal user behavior,
the activity should be investigated to determine whether
it represents malicious credential abuse, legitimate
user error, or an operational configuration issue.

## Alternative Hypotheses

Repeated authentication failures may also result from:

- Incorrect passwords entered by legitimate users.
- Expired or recently changed passwords.
- Outdated cached credentials.
- Misconfigured service accounts.
- Applications using invalid credentials.
- Scheduled tasks using outdated passwords.
- Authorized administrative testing.

The presence of repeated authentication failures
alone is insufficient to establish malicious intent.

## Technologies Utilized

| Technology | Investigation Purpose |
|---|---|
| Wazuh SIEM | Centralized security monitoring |
| Windows Server | Authentication telemetry |
| Active Directory | Identity management |
| Kerberos | Domain authentication |
| Windows 11 | Controlled test workstation |
| Windows Event Viewer | Local security event analysis |
| PowerShell | Security event investigation |
| Bash | SIEM administration |
| jq | Structured alert analysis |
| JSON | Security event representation |
| Python | Automated alert enrichment |
| AbuseIPDB | IP reputation integration |
| MITRE ATT&CK | Threat behavior classification |
| SHA-256 | Evidence integrity validation |
| VMware ESXi | Virtualized laboratory infrastructure |

## Investigation Architecture

```mermaid
flowchart TD
    A["WIN11-01 Workstation"] --> B["Controlled Authentication Testing"]
    B --> C["DC01 Domain Controller"]
    C --> D["Kerberos Authentication Failure"]
    D --> E["Windows Security Event"]
    E --> F["Wazuh Agent"]
    F --> G["Wazuh Manager"]
    G --> H["Custom Detection Rule 100101"]
    H --> I["Security Alert"]
    I --> J["MITRE ATT&CK T1110"]
    I --> K["SOC Analyst Investigation"]
    I --> L["Python Alert Enrichment"]
    L --> M["Asset Identification"]
    L --> N["Threat Intelligence"]
    M --> O["Risk Scoring"]
    N --> O
    O --> P["P2 Incident Registration"]
    P --> Q["Incident Documentation"]
```

## Investigation Scope

The investigation was conducted within a controlled
and authorized cybersecurity laboratory.

### Systems Within Scope

- Windows Server domain controller.
- Windows 11 domain-integrated workstation.
- Active Directory authentication infrastructure.
- Wazuh SIEM.
- Python security automation framework.
- Dedicated laboratory test accounts.

No external production systems or unauthorized
third-party infrastructure were involved.

## Data Sources

| Data Source | Investigation Value |
|---|---|
| Windows Security Logs | Authentication event evidence |
| Active Directory | Account and identity context |
| Wazuh Alerts | Centralized detection evidence |
| Wazuh Agent Metadata | Asset identification |
| JSON Alert Records | Structured event analysis |
| Asset Inventory | Endpoint classification |
| Enriched Alert Records | Risk and threat context |
| Incident Register | Incident tracking |

## Windows Security Event Reference

| Event ID | Description | Investigation Value |
|---|---|---|
| 4624 | Successful logon | Identify successful authentication |
| 4625 | Failed logon | Identify invalid credentials |
| 4740 | User account locked out | Confirm lockout activity |
| 4768 | Kerberos TGT requested | Investigate ticket requests |
| 4769 | Kerberos service ticket requested | Investigate service access |
| 4771 | Kerberos pre-authentication failed | Investigate Kerberos failures |
| 4776 | Credential validation attempted | Investigate NTLM authentication |

Event ID 4771 is particularly relevant to
Kerberos authentication failure investigations.

The listed events represent investigative data
sources. Not every event was independently
confirmed in the retained evidence for this case.

## Investigation Methodology

### 1. Establish Authentication Context

Reviewed the Active Directory environment and
identified the dedicated laboratory accounts and
systems involved in authentication testing.

Investigation considerations included:

- Source workstation identity.
- Target account identity.
- Domain controller identity.
- Expected authentication behavior.
- Account security policies.
- Available security telemetry.

### 2. Generate Controlled Authentication Activity

Performed authorized invalid authentication attempts
using a dedicated laboratory account.

The testing was intended to evaluate:

- Windows authentication event generation.
- Account lockout behavior.
- Wazuh security alert generation.
- Custom authentication detection functionality.
- Automated security analysis capabilities.

### 3. Investigate Windows Security Events

Reviewed authentication-related security activity
to understand the relationship between failed
authentication attempts and account lockout behavior.

The investigation focused on:

- Event identifiers.
- Authentication timestamps.
- Target account information.
- Source system information.
- Authentication failure context.

### 4. Validate SIEM Detection

Monitored Wazuh for security alerts generated
by the controlled authentication activity.

Successfully observed custom detection rule
100101 triggering during laboratory testing.

### 5. Analyze Structured Alert Data

Reviewed Wazuh JSON alert records to identify
relevant security investigation attributes.

Key attributes included:

- Detection rule ID.
- Detection severity.
- Event timestamp.
- Monitored endpoint.
- Source IP address.
- Target account.
- Detection description.

### 6. Apply Threat Intelligence and Risk Context

Subsequent Python-based enrichment added
investigative context to the generated alert.

Enrichment capabilities included:

- Asset identification.
- Asset criticality.
- MITRE ATT&CK classification.
- IP reputation analysis.
- Investigation recommendations.
- Risk scoring.
- Incident prioritization.

### 7. Register the Security Incident

The automated incident management framework
generated an incident record for further
investigation and tracking.

The recorded incident status was OPEN.

## Threat-Hunting Queries

The following queries provide representative
investigation procedures for reproducing
and extending the laboratory investigation.

### Hunt 01 — Kerberos Authentication Failures

PowerShell:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4771
    StartTime = (Get-Date).AddHours(-24)
} | Select-Object TimeCreated, Id, MachineName, Message
```

Investigation objective:

Identify Kerberos pre-authentication failures
recorded within the previous 24 hours.

### Hunt 02 — Failed Windows Authentication

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4625
    StartTime = (Get-Date).AddHours(-24)
} | Select-Object TimeCreated, Id, Message
```

Investigation objective:

Identify failed Windows logon attempts and
review relevant authentication context.

### Hunt 03 — Account Lockout Activity

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4740
    StartTime = (Get-Date).AddHours(-24)
} | Select-Object TimeCreated, Id, Message
```

Investigation objective:

Determine whether repeated authentication
failures were associated with account lockouts.

### Hunt 04 — Successful Authentication Activity

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4624
    StartTime = (Get-Date).AddHours(-24)
} | Select-Object TimeCreated, Id, Message
```

Investigation objective:

Identify successful authentication activity
that may require correlation with earlier
authentication failures.

Successful logons must be correlated by
account, source system, logon type, and time
before drawing conclusions about compromise.

### Hunt 05 — Wazuh Custom Detection Monitoring

```bash
sudo tail -n 0 -F /var/ossec/logs/alerts/alerts.json |
jq --unbuffered -c '
select((.rule.id | tostring) == "100101") |
{
    timestamp,
    rule_id: .rule.id,
    rule_level: .rule.level,
    agent: .agent.name,
    event_id: .data.win.system.eventID,
    source_ip: .data.win.eventdata.ipAddress,
    target_account: .data.win.eventdata.targetUserName,
    description: .rule.description
}'
```

Investigation objective:

Monitor newly generated custom authentication
alerts and extract relevant investigative fields.

### Hunt 06 — Historical Detection Analysis

```bash
sudo jq -c '
select((.rule.id | tostring) == "100101") |
{
    timestamp,
    agent: .agent.name,
    source_ip: .data.win.eventdata.ipAddress,
    target_account: .data.win.eventdata.targetUserName,
    description: .rule.description
}' /var/ossec/logs/alerts/alerts.json
```

Investigation objective:

Review matching alerts within the current
Wazuh alert file.

Older alerts may require searching archived
files or the Wazuh Indexer.

## Wazuh Dashboard Investigation Queries

The following are example dashboard filters.

### Custom Authentication Detection

```text
rule.id:"100101"
```

### Kerberos Authentication Failure

```text
data.win.system.eventID:"4771"
```

### Account Lockout

```text
data.win.system.eventID:"4740"
```

### Domain Controller Activity

```text
agent.name:"DC01"
```

### Target Account Investigation

```text
data.win.eventdata.targetUserName:"siemtest"
```

### Combined Authentication Investigation

```text
agent.name:"DC01" AND data.win.system.eventID:"4771"
```

Search results depend on the selected time range,
indexed data, available fields, and alert retention.

## Observed Detection Results

The following table summarizes values observed
during detection and subsequent enrichment testing.

| Attribute | Observed Value |
|---|---|
| Custom Rule ID | 100101 |
| Rule Severity | 10 |
| Target Account | siemtest |
| Source Asset | WIN11-01 |
| Asset Criticality | MEDIUM |
| MITRE Technique | T1110 |
| MITRE Technique Name | Brute Force |
| MITRE Tactic | Credential Access |
| Detection Confidence | MEDIUM |
| Risk Score | 60 |
| Risk Level | HIGH |
| Incident Priority | P2 |
| Incident Status | OPEN |

Internal source IP addresses have been omitted
from public documentation.

## Incident Timeline

The following represents the reconstructed
sequence of laboratory activities rather than
a timestamp-verified forensic timeline.

| Sequence | Activity | Result |
|---|---|---|
| 01 | Authentication testing initiated | Authorized test activity |
| 02 | Invalid credentials submitted | Authentication failures generated |
| 03 | Account security policy tested | Lockout behavior observed |
| 04 | Windows security telemetry reviewed | Authentication context investigated |
| 05 | Custom Wazuh rule triggered | Detection validated |
| 06 | Alert data examined | Security attributes identified |
| 07 | MITRE ATT&CK enrichment applied | T1110 classification |
| 08 | Asset and risk context applied | Risk score 60 |
| 09 | Incident priority assigned | P2 |
| 10 | Incident record generated | OPEN |

Exact event timestamps will be added after
reviewing the original security evidence.

## MITRE ATT&CK Classification

| Attribute | Classification |
|---|---|
| Technique ID | T1110 |
| Technique Name | Brute Force |
| Tactic ID | TA0006 |
| Tactic Name | Credential Access |
| Detection Method | Authentication Event Correlation |
| Primary Data Source | Windows Authentication Telemetry |

### Related Threat-Hunting Opportunities

| Technique | Description | Status |
|---|---|---|
| T1110.001 | Password Guessing | Related investigation opportunity |
| T1110.003 | Password Spraying | Planned |
| T1110.004 | Credential Stuffing | Planned |
| T1078 | Valid Accounts | Planned |
| T1558 | Steal or Forge Kerberos Tickets | Planned |

The observed behavior supports a general
T1110 classification.

Additional evidence would be required to
classify specific brute-force sub-techniques
or establish successful credential compromise.

## Automated Risk Assessment

The DotsonLab security automation framework
evaluates alerts using multiple contextual
security attributes.

```mermaid
flowchart LR
    A["Wazuh Alert"] --> B["Rule Severity"]
    A --> C["Asset Criticality"]
    A --> D["Detection Confidence"]
    A --> E["IP Reputation"]
    B --> F["Risk Scoring Engine"]
    C --> F
    D --> F
    E --> F
    F --> G["Risk Score: 60"]
    G --> H["HIGH Risk"]
    H --> I["P2 Priority"]
    I --> J["Incident Register"]
```

### Observed Risk Classification

| Attribute | Result |
|---|---|
| Risk Score | 60 |
| Risk Level | HIGH |
| Incident Priority | P2 |
| Incident Status | OPEN |

The HIGH classification indicates that the
custom scoring framework considers the alert
worthy of prioritized investigation.

It does not independently establish that
malicious activity or compromise occurred.

## Indicators and Behavioral Observables

| Observable | Investigation Value |
|---|---|
| Repeated authentication failures | Potential credential abuse |
| Kerberos pre-authentication failure | Authentication anomaly |
| Account lockout activity | Potential repeated invalid credentials |
| Source workstation identity | Asset attribution |
| Target account identity | Affected identity |
| Custom rule 100101 | Detection reference |
| Authentication timestamps | Event correlation |
| Successful logons following failures | Potential compromise investigation |

These are behavioral observables rather than
confirmed malicious indicators of compromise.

## Analyst Findings

### Finding 01 — Custom Detection Successfully Triggered

Custom Wazuh rule 100101 successfully identified
repeated authentication failures during controlled
laboratory testing.

### Finding 02 — Account Security Policy Validated

Account lockout behavior was observed during
authorized authentication testing.

This demonstrated the relationship between
repeated invalid credentials and account
security controls.

### Finding 03 — Threat Classification Established

The authentication detection was mapped to
MITRE ATT&CK technique T1110 — Brute Force.

### Finding 04 — Automated Risk Prioritization Validated

Subsequent alert enrichment generated a
risk score of 60 and assigned a P2 priority.

### Finding 05 — Automated Incident Registration Validated

The security automation framework generated
an incident record for investigation and tracking.

### Finding 06 — Asset Correlation Challenge Identified

A subsequent workstation IP address change
introduced challenges when searching and
correlating authentication telemetry.

The IP address change was not conclusively
established as the cause of missing alerts.

This highlighted the importance of correlating
stable agent identifiers, hostnames, account
information, and network addressing.

### Finding 07 — No Confirmed Unauthorized Compromise

The observed activity was generated through
authorized laboratory testing.

The available evidence does not establish
unauthorized access, credential theft,
lateral movement, or data exfiltration.

## Incident Investigation Workflow

```mermaid
flowchart TD
    A["Authentication Alert"] --> B["Identify Target Account"]
    B --> C["Identify Source System"]
    C --> D["Review Authentication Timeline"]
    D --> E["Investigate Account Lockouts"]
    E --> F["Review Successful Logons"]
    F --> G["Validate Asset Identity"]
    G --> H["Review Threat Intelligence"]
    H --> I{"Authorized Activity?"}
    I -->|Yes| J["Document Authorized Test"]
    I -->|No or Unknown| K["Escalate Investigation"]
    K --> L["Assess Potential Compromise"]
    L --> M["Recommend Containment"]
    J --> N["Document Findings"]
    M --> N
```

## Recommended Response Actions

For comparable suspicious activity in an
operational enterprise environment:

1. Validate the affected account and source system.
2. Determine whether the activity was authorized.
3. Review failed and successful authentication events.
4. Investigate account lockout activity.
5. Review endpoint and identity telemetry.
6. Validate asset inventory information.
7. Investigate relevant threat intelligence.
8. Assess potential account compromise.
9. Escalate according to organizational procedures.
10. Recommend containment if supported by evidence.
11. Preserve relevant security evidence.
12. Document investigation findings.

These actions represent recommended procedures
rather than containment actions performed
during this authorized laboratory test.

## Evidence Preservation

Relevant evidence for this investigation includes:

- Windows authentication event records.
- Wazuh security alert records.
- Custom detection rule configuration.
- Enriched JSON alert records.
- Incident registration records.
- Asset inventory information.
- Detection validation screenshots.
- SHA-256 evidence integrity records.

Evidence integrity verification was subsequently
tested within the DotsonLab automation project.

Original evidence and verified hashes will
be documented in the evidence validation phase.

## Investigation Limitations

- Testing occurred within a controlled home laboratory.
- Enterprise-scale authentication baselines are not established.
- Exact event timestamps require original evidence review.
- Formal false-positive testing remains incomplete.
- Formal false-negative testing remains incomplete.
- Source IP changes may affect asset correlation.
- Not every authentication event generates a SIEM alert.
- Successful credential compromise was not established.
- Memory and disk forensic examinations were not
  performed as part of this specific investigation.
- Cloud identity telemetry was outside the investigation scope.

## Technical Accomplishments

- Conducted a hypothesis-driven authentication investigation.
- Investigated repeated Kerberos authentication failures.
- Validated custom Wazuh detection rule 100101.
- Investigated Active Directory account lockout behavior.
- Analyzed structured security alert records.
- Applied MITRE ATT&CK threat classification.
- Integrated automated threat intelligence context.
- Validated risk-based security alert prioritization.
- Generated an automated incident record.
- Identified asset correlation limitations.
- Developed repeatable threat-hunting queries.
- Documented findings and response recommendations.
- Distinguished authorized testing from confirmed compromise.

## Skills Demonstrated

- Cyber threat hunting
- Hypothesis-driven investigation
- SOC operations
- SIEM analysis
- Detection engineering
- Windows security event analysis
- Active Directory security
- Kerberos authentication analysis
- Credential abuse investigation
- MITRE ATT&CK classification
- Threat intelligence enrichment
- Risk assessment
- Incident prioritization
- Security automation
- Evidence preservation concepts
- Analytical reasoning
- Technical report writing

## Supporting Evidence

Original screenshots and sanitized security
records will be added when available.

Planned evidence includes:

- Windows authentication failure events.
- Account lockout testing.
- Wazuh custom detection rule 100101.
- Kerberos authentication security alerts.
- Real-time JSON alert monitoring.
- MITRE ATT&CK enrichment results.
- Python risk-scoring output.
- P2 incident registration.
- Incident tracking records.
- Evidence integrity validation.

## Future Threat-Hunting Development

- Password spraying detection.
- Authentication behavior baselining.
- Suspicious successful logon analysis.
- Privileged account monitoring.
- Kerberos ticket anomaly investigations.
- Lateral movement detection.
- Sysmon telemetry correlation.
- Microsoft Sentinel and KQL investigations.
- Automated threat-hunting workflows.
- Detection coverage measurement.
- Memory forensics using Volatility.
- File-system analysis using Autopsy.
- Network forensics using Wireshark.
- Cross-source forensic timeline reconstruction.

## Investigation Conclusion

Successfully validated a custom authentication
detection and associated security automation
capabilities within the DotsonLab enterprise
SOC environment.

The investigation demonstrated the ability to
identify suspicious authentication behavior,
analyze security telemetry, apply MITRE ATT&CK
classification, assess contextual risk, and
generate an incident record for further analysis.

This project establishes a foundation for
advanced cyber threat hunting, identity security
investigations, detection engineering, and
digital forensic incident response.

## References

- MITRE ATT&CK — Brute Force:
  https://attack.mitre.org/techniques/T1110/

- Wazuh Documentation:
  https://documentation.wazuh.com/

- Microsoft Windows Security Auditing:
  https://learn.microsoft.com/en-us/windows/security/

## Next Phase

Wazuh Service Recovery and SIEM Infrastructure
Troubleshooting.

---

Author: De'Angelo Dotson

Project: DotsonLab Enterprise SOC/SIEM Home Lab

Environment: Independent Cybersecurity Laboratory

Classification: Authorized Security Research
