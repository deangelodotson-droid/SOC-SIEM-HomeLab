# Phase 15 — End-to-End SOC Incident Investigation and Incident Response Reporting

![Status](https://img.shields.io/badge/Status-Lab%20Validation%20Complete-success)
![Category](https://img.shields.io/badge/Category-Incident%20Response-red)
![SIEM](https://img.shields.io/badge/SIEM-Wazuh-blue)
![Framework](https://img.shields.io/badge/Framework-MITRE%20ATT%26CK-red)
![Language](https://img.shields.io/badge/Automation-Python-blue)
![Intelligence](https://img.shields.io/badge/Intelligence-AbuseIPDB-purple)
![Forensics](https://img.shields.io/badge/DFIR-SHA--256-green)
![Severity](https://img.shields.io/badge/Risk-HIGH-orange)
![Priority](https://img.shields.io/badge/Priority-P2-orange)
![Environment](https://img.shields.io/badge/Environment-DotsonLab-black)

# Security Operations Center Incident Report

## 1. Executive Summary

Conducted an end-to-end security operations
investigation within the DotsonLab enterprise
SOC/SIEM home laboratory.

The investigation focused on repeated Kerberos
authentication failures generated through
authorized Active Directory security testing.

A custom Wazuh detection rule identified
authentication failure behavior associated
with the MITRE ATT&CK Brute Force technique.

The security alert was processed through
a custom Python-based enrichment framework
incorporating internal asset identification,
MITRE ATT&CK classification, threat intelligence,
contextual risk scoring, and investigation
recommendations.

The automation framework generated a HIGH-risk
security record with a numerical risk score
of 60 and a P2 investigation priority.

A structured incident record was subsequently
created and registered within the automated
incident management framework.

Separate SHA-256 hash verification testing
demonstrated successful digital evidence
integrity validation.

The project demonstrates the integration of
enterprise infrastructure, security monitoring,
detection engineering, threat hunting,
security automation, incident management,
and digital forensic principles.

All activity occurred within an authorized
independent cybersecurity laboratory.

## 2. Incident Identification

| Attribute | Incident Information |
|---|---|
| Incident ID | INC-20261123-8CF32ED1 |
| Incident Date | November 23, 2026 |
| Incident Name | Kerberos Authentication Failure Investigation |
| Incident Category | Authentication Security |
| Detection Source | Wazuh SIEM |
| Detection Rule | 100101 |
| Native Rule Severity | 10 |
| Risk Score | 60 |
| Risk Classification | HIGH |
| Incident Priority | P2 |
| Recorded Status | OPEN |
| Assigned Analyst | Unassigned |
| Environment | SOC-HOMELAB |
| Investigation Type | Authorized Security Simulation |
| Document Author | De'Angelo Dotson |

The incident date is consistent with the
observed incident identifier.

The exact creation timestamp requires
verification against the original record.

## 3. Investigation Objectives

- Validate centralized security monitoring.
- Identify suspicious authentication behavior.
- Validate custom Wazuh detection rules.
- Investigate repeated Kerberos failures.
- Identify the originating workstation.
- Identify the affected domain account.
- Apply MITRE ATT&CK threat classification.
- Incorporate available threat intelligence.
- Evaluate contextual security risk.
- Generate investigation recommendations.
- Validate automated alert enrichment.
- Generate structured incident records.
- Maintain a centralized incident register.
- Apply digital evidence integrity principles.
- Document investigation findings.
- Identify security improvement opportunities.

## 4. Enterprise Laboratory Environment

| Infrastructure Component | Function |
|---|---|
| VMware ESXi | Virtualized infrastructure |
| Windows Server | Enterprise identity services |
| DC01 | Active Directory domain controller |
| WIN11-01 | Domain-joined Windows workstation |
| WAZUH01 | Centralized security monitoring |
| Wazuh Agents | Endpoint security telemetry |
| Kali Linux | Authorized security testing |
| Active Directory | Identity and access management |
| Kerberos | Domain authentication |
| Python 3 | Security automation |
| AbuseIPDB | External IP reputation intelligence |
| MITRE ATT&CK | Threat behavior classification |
| JSON and JSONL | Structured security records |
| CSV | Centralized incident tracking |
| SHA-256 | Evidence integrity verification |

Internal network addresses and sensitive
configuration information have been excluded
from public documentation.

## 5. Enterprise Security Architecture

```mermaid
flowchart TD
    A["VMware ESXi Infrastructure"] --> B["DC01 Domain Controller"]
    A --> C["WIN11-01 Workstation"]
    A --> D["WAZUH01 SIEM"]
    A --> E["Kali Linux"]

    C -->|"Domain Authentication"| B
    B -->|"Security Events"| D
    C -->|"Endpoint Telemetry"| D

    D --> F["Custom Detection Rule 100101"]
    F --> G["Python Alert Enrichment"]
    G --> H["MITRE ATT&CK"]
    G --> I["Asset Intelligence"]
    G --> J["AbuseIPDB Integration"]

    H --> K["Contextual Risk Scoring"]
    I --> K
    J --> K

    K --> L["HIGH Risk - Score 60"]
    L --> M["P2 Incident Priority"]
    M --> N["Incident JSON Record"]
    M --> O["CSV Incident Register"]

    N --> P["SOC Investigation"]
    O --> P
    P --> Q["Evidence Preservation Workflow"]
    Q --> R["Incident Reporting"]
```

The diagram illustrates the functional
laboratory architecture and proposed
evidence preservation workflow.

## 6. Incident Detection

Repeated authentication failures were
generated within the Active Directory
environment during authorized security
testing.

The activity was intended to validate
authentication monitoring, custom detection
logic, and security alert processing.

### Custom Detection Rule

| Attribute | Value |
|---|---|
| Rule ID | 100101 |
| Rule Level | 10 |
| Detection Category | Authentication Security |
| Detection Behavior | Repeated Kerberos Authentication Failures |
| Correlation Window | 60 Seconds |
| Threat Classification | Brute Force |
| MITRE Technique | T1110 |

The exact rule frequency threshold and
complete XML configuration require
verification against the original rule file.

### Detection Validation

The custom Wazuh detection rule was
successfully validated and triggered
during laboratory testing.

Earlier rule configuration errors were
corrected, and the detection configuration
was successfully validated.

The detection remained operational
following a Wazuh service restart.

## 7. Windows Authentication Investigation

Windows authentication records provide
important context when investigating
potential credential-based threats.

### Relevant Windows Security Events

| Event ID | Description | Investigation Value |
|---|---|---|
| 4624 | Successful Logon | Identify successful authentication |
| 4625 | Failed Logon | Investigate unsuccessful authentication |
| 4740 | Account Lockout | Identify account lockout activity |
| 4768 | Kerberos TGT Request | Investigate Kerberos authentication |
| 4769 | Kerberos Service Ticket Request | Investigate service access |
| 4771 | Kerberos Pre-Authentication Failure | Investigate Kerberos failures |
| 4776 | Credential Validation | Investigate credential validation activity |
| 1102 | Security Audit Log Cleared | Investigate possible evidence removal |

These event identifiers represent relevant
investigation references.

Not every listed event was independently
observed during the documented incident.

## 8. Affected Asset and Account

### Source Asset

| Attribute | Observed Value |
|---|---|
| Hostname | WIN11-01 |
| Operating System | Windows 11 |
| Asset Role | Domain-Joined Workstation |
| Asset Criticality | MEDIUM |
| Environment | SOC-HOMELAB |

### Monitored Infrastructure

| Attribute | Value |
|---|---|
| Hostname | DC01 |
| Asset Role | Active Directory Domain Controller |
| Authentication Protocol | Kerberos |
| Monitoring Platform | Wazuh |

### Target Account

| Attribute | Value |
|---|---|
| Account Name | siemtest |
| Account Type | Laboratory Domain Test Account |
| Investigation Category | Authentication Security |
| Activity Context | Authorized Security Testing |

The source workstation and monitored
domain controller represent different
roles within the authentication workflow.

## 9. MITRE ATT&CK Threat Classification

| Attribute | Classification |
|---|---|
| Framework | MITRE ATT&CK |
| Tactic ID | TA0006 |
| Tactic | Credential Access |
| Technique ID | T1110 |
| Technique | Brute Force |
| Custom Detection Confidence | MEDIUM |
| Associated Detection Rule | 100101 |

### Threat Behavior Analysis

Repeated authentication failures may
indicate attempts to obtain access
through repeated credential guessing.

However, similar behavior can also
result from legitimate operational
conditions, including:

- Incorrect user credentials.
- Expired passwords.
- Cached credentials.
- Misconfigured applications.
- Service account authentication failures.
- Authorized security testing.

The observed laboratory activity was
generated intentionally for detection
validation.

The MITRE ATT&CK mapping identifies
behavioral characteristics rather than
establishing malicious intent.

## 10. Threat Intelligence Analysis

The security automation framework
incorporates AbuseIPDB as an external
IP reputation intelligence provider.

Threat intelligence integration supports:

- Public IP reputation investigation.
- Abuse confidence score analysis.
- Historical abuse context.
- Infrastructure reputation assessment.
- Contextual risk adjustments.
- Intelligence-driven alert prioritization.

The originating workstation was associated
with the internal laboratory environment.

Internal asset identification provides
more relevant context for private
network addresses than external IP
reputation services.

No verified external malicious IP
reputation finding is claimed for
this specific incident.

## 11. Contextual Risk Assessment

The custom Python risk-scoring engine
incorporates multiple security factors.

### Risk Assessment Inputs

| Component | Observed Value |
|---|---|
| Wazuh Rule ID | 100101 |
| Native Rule Severity | 10 |
| Asset Criticality | MEDIUM |
| Asset Criticality Points | 20 |
| Detection Confidence | MEDIUM |
| Detection Confidence Points | 15 |
| MITRE Technique | T1110 |
| Final Risk Score | 60 |
| Risk Classification | HIGH |
| Incident Priority | P2 |

The exact native severity weighting
formula requires verification against
the original Python source code.

### Separate Reputation Risk Testing

Controlled reputation tests demonstrated
the following scoring behavior.

| Test | Base Score | Abuse Confidence | Adjustment | Final Score | Classification |
|---|---:|---:|---:|---:|---|
| Baseline | 60 | 0 | 0 | 60 | HIGH |
| Elevated Reputation | 60 | 85 | 25 | 85 | CRITICAL |

The reputation confidence score of 85
was a controlled test input.

It was not an observed malicious
reputation result for the source
workstation in this incident.

## 12. Security Automation Pipeline

The incident investigation incorporates
multiple Python security automation
components.

| Module | Function |
|---|---|
| soc_enrichment.py | Security alert enrichment |
| risk_scoring.py | Contextual risk calculation |
| mitre_enrichment.py | Threat behavior classification |
| investigation_recommendations.py | Investigation guidance |
| incident_tracker.py | Incident register maintenance |
| AbuseIPDB Integration | IP reputation intelligence |
| Asset Enrichment | Internal asset identification |

### Automated Processing Workflow

```mermaid
flowchart LR
    A["Security Alert"] --> B["Field Extraction"]
    B --> C["Asset Enrichment"]
    C --> D["MITRE Classification"]
    D --> E["Threat Intelligence"]
    E --> F["Risk Calculation"]
    F --> G["Incident Priority"]
    G --> H["Enriched JSONL"]
    H --> I["Incident Registration"]
    I --> J["Analyst Review"]
```

The workflow illustrates the integrated
functional capabilities rather than
an exact execution trace.

## 13. Security Alert Analysis

### Wazuh Alert Location

```text
/var/ossec/logs/alerts/alerts.json
```

### Monitor Domain Controller Security Alerts

```bash
sudo tail -n 0 -F /var/ossec/logs/alerts/alerts.json |
jq --unbuffered -c '
select(.agent.name == "DC01") |
{
    timestamp,
    rule_id: .rule.id,
    event_id: .data.win.system.eventID,
    description: .rule.description
}'
```

This command was used during laboratory
troubleshooting to monitor newly
generated domain controller alerts.

### Filter Custom Authentication Detections

```bash
sudo jq -c '
select((.rule.id | tostring) == "100101") |
{
    timestamp,
    rule_id: .rule.id,
    agent: .agent.name,
    event_id: .data.win.system.eventID,
    source_ip: .data.win.eventdata.ipAddress,
    target_account: .data.win.eventdata.targetUserName
}' /var/ossec/logs/alerts/alerts.json
```

This command represents a repeatable
investigation procedure for reviewing
custom authentication detections.

## 14. Enriched Security Record

The following JSON record reconstructs
the observed laboratory investigation
values.

```json
{
  "rule_id": "100101",
  "rule_level": 10,
  "source_asset": "WIN11-01",
  "source_ip": "REDACTED",
  "target_account": "siemtest",
  "asset_criticality": "MEDIUM",
  "mitre": {
    "technique_id": "T1110",
    "technique_name": "Brute Force",
    "tactic": "Credential Access",
    "confidence": "MEDIUM"
  },
  "risk_score": 60,
  "risk_level": "HIGH",
  "incident_priority": "P2"
}
```

This record is a sanitized reconstruction,
not an unmodified original alert export.

## 15. Automated Incident Registration

The security automation framework
successfully generated a structured
incident record.

### Incident Identifier

```text
INC-20261123-8CF32ED1
```

### Incident Record Location

```text
~/soc-automation/threat-intelligence/incidents/
```

### Incident JSON File

```text
INC-20261123-8CF32ED1.json
```

### Centralized Incident Register

```text
incident_register.csv
```

### Observed Incident Tracker Output

```text
Incident register updated: 1 incidents.
```

This output confirmed successful
registration of one security incident
within the centralized incident register.

## 16. Incident Record

```json
{
  "incident_id": "INC-20261123-8CF32ED1",
  "created_at": "REDACTED",
  "status": "OPEN",
  "assigned_analyst": "",
  "rule_id": "100101",
  "source_ip": "REDACTED",
  "target_account": "siemtest",
  "risk_score": 60,
  "risk_level": "HIGH",
  "incident_priority": "P2"
}
```

The record reconstructs the observed
incident register fields.

The exact timestamp and internal
network address have been excluded
from public documentation.

## 17. Incident Investigation Timeline

| Sequence | Investigation Activity | Result |
|---|---|---|
| 01 | Authorized authentication testing | Performed |
| 02 | Authentication failure monitoring | Validated |
| 03 | Custom Wazuh detection | Triggered |
| 04 | MITRE ATT&CK classification | T1110 |
| 05 | Internal asset enrichment | WIN11-01 |
| 06 | Detection confidence assessment | MEDIUM |
| 07 | Contextual risk calculation | 60 |
| 08 | Risk classification | HIGH |
| 09 | Incident prioritization | P2 |
| 10 | Enriched security record generation | Successful |
| 11 | Incident record creation | Successful |
| 12 | Centralized incident registration | Successful |

This table represents the functional
investigation sequence.

Exact event timestamps and processing
durations require original evidence
verification.

SHA-256 integrity verification was
also validated as a separate
laboratory activity.

## 18. Investigation Hypotheses

### Hypothesis 1 — Credential Guessing

Repeated authentication failures may
indicate an attempt to gain access
through credential guessing.

Supporting observations:

- Repeated authentication failures.
- Custom authentication detection.
- MITRE ATT&CK T1110 classification.

### Hypothesis 2 — Legitimate Authentication Errors

Repeated authentication failures may
result from incorrect credentials,
cached passwords, or application
configuration problems.

### Hypothesis 3 — Authorized Security Testing

Authentication failures may originate
from controlled security validation
activities.

### Investigation Assessment

The documented activity originated
from authorized laboratory testing.

The detection successfully identified
behavior associated with repeated
authentication failures.

No unauthorized account compromise
was established by the available
laboratory results.

## 19. Investigation Findings

| Finding | Assessment |
|---|---|
| Authentication failures detected | Confirmed |
| Custom Wazuh detection triggered | Confirmed |
| Source asset enrichment | Validated |
| Target account identified | siemtest |
| MITRE ATT&CK mapping | T1110 |
| Contextual risk score | 60 |
| Risk classification | HIGH |
| Incident priority | P2 |
| Incident record generated | Confirmed |
| Incident register updated | Confirmed |
| Unauthorized account access | Not established |
| Successful malicious authentication | Not established |
| Privilege escalation | Not established |
| Lateral movement | Not established |
| Data exfiltration | Not established |
| Activity authorization | Authorized laboratory testing |

The absence of established malicious
activity should not be interpreted as
proof that every possible security
event was examined.

## 20. Indicators and Investigation Artifacts

| Indicator or Artifact | Value |
|---|---|
| Source Host | WIN11-01 |
| Monitored Domain Controller | DC01 |
| Target Account | siemtest |
| Detection Rule | 100101 |
| MITRE Technique | T1110 |
| Incident ID | INC-20261123-8CF32ED1 |
| Source IP | Redacted |
| Risk Score | 60 |
| Incident Priority | P2 |

These values represent investigation
artifacts and behavioral indicators.

They are not confirmed malicious
indicators of compromise.

## 21. Account Lockout Validation

During the broader Active Directory
laboratory project, repeated incorrect
password attempts were used to
validate account lockout behavior.

A 15-minute account lockout period
was observed, followed by expiration
of the lockout.

This demonstrated the operation of
an identity security control within
the laboratory.

The exact lockout threshold and
correlation with the specific
registered incident require
additional evidence verification.

## 22. Evidence Preservation and Integrity

Digital forensic principles were
incorporated into the broader SOC
laboratory project.

SHA-256 hash verification was
successfully performed, producing
matching hash values.

### Evidence Integrity Results

| Attribute | Result |
|---|---|
| Hashing Algorithm | SHA-256 |
| Hash Generation | Successful |
| Hash Comparison | Matching |
| Integrity Validation | Passed |
| Original Hash Digests | Supporting Evidence Pending |
| Exact Hashed Artifacts | Requires Verification |

Matching hashes provide strong
evidence that the tested data
remained consistent with its
recorded baseline.

A formal chain of custody and
complete incident evidence package
remain future development objectives.

## 23. Proposed Incident Evidence Inventory

| Evidence ID | Artifact | Status |
|---|---|---|
| EVID-001 | Original Wazuh Alert Export | Publication Pending |
| EVID-002 | Windows Authentication Event Export | Publication Pending |
| EVID-003 | Enriched JSONL Record | Publication Pending |
| EVID-004 | Incident JSON Record | Publication Pending |
| EVID-005 | Incident Register CSV | Publication Pending |
| EVID-006 | SHA-256 Verification Output | Publication Pending |
| EVID-007 | Custom Wazuh Rule Configuration | Publication Pending |
| EVID-008 | Python Risk-Scoring Output | Publication Pending |
| EVID-009 | Investigation Report | Documented |

The evidence identifiers are proposed
references rather than a verified
chain of custody inventory.

## 24. Incident Response Recommendations

The following actions represent
recommended procedures for a similar
authentication incident in an
operational environment.

### Immediate Investigation

- Identify the originating workstation.
- Verify the affected account.
- Review authentication failure records.
- Investigate related account lockout events.
- Review successful authentication activity.
- Determine whether the activity was authorized.
- Review related endpoint security telemetry.
- Evaluate the affected asset's criticality.

### Conditional Containment

If unauthorized activity is confirmed:

- Escalate the incident to appropriate personnel.
- Restrict suspicious account access when authorized.
- Review active authentication sessions.
- Consider endpoint isolation where justified.
- Preserve relevant security evidence.
- Evaluate potential additional affected systems.

### Remediation

Where supported by investigation findings:

- Reset compromised credentials.
- Review account permissions.
- Investigate authentication misconfigurations.
- Review account lockout policies.
- Strengthen authentication controls.
- Review endpoint security configuration.
- Implement appropriate detection improvements.

### Recovery

- Validate authorized account access.
- Confirm security monitoring functionality.
- Monitor for recurring authentication failures.
- Verify remediation effectiveness.
- Document investigation outcomes.

These actions represent conditional
response recommendations.

Automated containment, credential
remediation, and recovery actions
were not required or validated for
the authorized laboratory incident.

## 25. Incident Disposition

| Attribute | Assessment |
|---|---|
| Investigation Context | Authorized Security Testing |
| Detection Outcome | Successful |
| Threat Classification | Brute Force Behavior |
| Confirmed Unauthorized Compromise | Not Established |
| Recommended Disposition | Authorized Security Simulation |
| Recorded Incident Status | OPEN |
| Formal Incident Closure | Not Performed |
| Automated Containment | Not Implemented |

The recommended disposition reflects
the known authorization of the
laboratory testing.

The recorded incident remains OPEN
in the observed incident register.

No unsupported claim of formal
incident closure is made.

## 26. Operational Challenges and Troubleshooting

### VMware ESXi Deployment

An initial Kali Linux boot issue
was encountered and corrected
during virtual machine deployment.

### Active Directory Configuration

Domain name resolution and
connectivity issues were investigated
and resolved during Active Directory
deployment.

### Windows 11 Integration

Windows 11 virtual machine
configuration and domain integration
challenges were addressed.

### Wazuh Detection Configuration

A custom rule XML configuration
error was corrected.

The Wazuh analysis configuration
was subsequently validated.

### Wazuh Service Recovery

A Wazuh manager startup timeout
was investigated.

Security monitoring services were
subsequently restored.

The definitive root cause was
not independently established.

### Python Development

A syntax error involving mismatched
parentheses was corrected within
the alert enrichment script.

Subsequent Python compilation
completed without reported errors.

### Dynamic IP Addressing

The source workstation's IP address
changed during later testing.

Subsequent authentication monitoring
did not immediately produce the
expected new alerts.

The relationship between the address
change and the missing alerts was
not conclusively established.

This identified an opportunity
to improve dynamic asset identification
and telemetry troubleshooting.

## 27. Lessons Learned

- Native SIEM severity alone does not
  provide complete organizational risk context.

- Asset criticality improves security
  investigation prioritization.

- MITRE ATT&CK provides standardized
  behavioral threat classification.

- External reputation intelligence must
  be interpreted alongside internal evidence.

- Private IP addresses require internal
  asset and network context.

- Dynamic addressing can complicate
  static asset inventory mappings.

- Security automation requires input
  validation and exception handling.

- Python syntax validation does not
  replace functional testing.

- Structured incident records improve
  investigation organization.

- Evidence hashing supports integrity
  verification but does not replace
  formal chain of custody.

- Detection of suspicious behavior
  does not independently establish
  malicious intent.

- Analyst oversight remains essential
  throughout incident response.

## 28. Security Improvement Roadmap

| Improvement | Proposed Benefit |
|---|---|
| DHCP and DNS Asset Correlation | Improve dynamic asset identification |
| Automated Alert Deduplication | Reduce redundant investigations |
| Continuous Processing Service | Improve automation availability |
| Pipeline Health Monitoring | Detect processing failures |
| Threat Intelligence Caching | Reduce repeated API requests |
| Multi-Provider Intelligence | Improve investigative context |
| Automated Evidence Collection | Improve evidence preservation |
| Automated SHA-256 Manifests | Improve integrity verification |
| Incident Status Management | Improve investigation tracking |
| Analyst Assignment | Improve case ownership |
| Incident Escalation Workflows | Improve response coordination |
| Automated Regression Testing | Improve software reliability |
| Security Metrics Dashboard | Improve operational visibility |
| Analyst Approval Workflows | Support controlled response |
| SOAR Integration | Extend security orchestration |
| Network Telemetry Integration | Expand threat-hunting coverage |

These improvements represent future
development objectives.

## 29. Project Validation Summary

| Security Capability | Validation Status |
|---|---|
| VMware ESXi Infrastructure | Implemented |
| Active Directory Deployment | Implemented |
| Windows 11 Domain Integration | Validated |
| Wazuh SIEM Deployment | Implemented |
| Endpoint Security Monitoring | Validated |
| Custom Detection Engineering | Validated |
| Kerberos Authentication Investigation | Validated |
| Wazuh Service Recovery | Completed |
| MITRE ATT&CK Integration | Validated |
| AbuseIPDB Integration | Implemented |
| Asset Enrichment | Validated |
| Python Risk Scoring | Validated |
| HIGH Risk Classification | Validated |
| CRITICAL Risk Test Classification | Validated |
| Automated Alert Enrichment | Validated |
| P2 Incident Prioritization | Validated |
| Incident JSON Generation | Validated |
| CSV Incident Registration | Validated |
| SHA-256 Hash Comparison | Validated |
| Formal Chain of Custody | Planned |
| Continuous Unattended Processing | Requires Verification |
| Automated Incident Containment | Planned |
| Formal Incident Closure | Not Performed |
| Enterprise Performance Testing | Planned |

## 30. Measurable Technical Results

| Measurement | Result |
|---|---|
| Custom Detection Rule | 100101 |
| Native Detection Severity | 10 |
| Detection Correlation Window | 60 Seconds |
| Observed Contextual Risk Score | 60 |
| Elevated Reputation Test Score | 85 |
| Reputation Risk Adjustment | 25 Points |
| Risk Classification Transition | HIGH to CRITICAL |
| Observed Incident Priority | P2 |
| Registered Security Incidents | 1 |
| Evidence Hash Comparison | Matching |
| Observed Account Lockout Duration | 15 Minutes |

The risk score increased by
approximately 41.7 percent during
the controlled reputation test.

This percentage represents a
numerical scoring change rather
than an increase in measured
probability of compromise.

## 31. Technical Accomplishments

- Designed and deployed a virtualized
  enterprise cybersecurity laboratory.

- Implemented Windows Server Active
  Directory infrastructure.

- Integrated a Windows 11 workstation
  into a domain environment.

- Deployed centralized Wazuh security
  monitoring capabilities.

- Configured endpoint security telemetry.

- Developed and validated custom
  authentication detection rules.

- Investigated repeated Kerberos
  authentication failures.

- Troubleshot security monitoring
  service availability issues.

- Integrated MITRE ATT&CK threat
  behavior classifications.

- Incorporated AbuseIPDB reputation
  intelligence into security automation.

- Developed a modular Python-based
  contextual risk-scoring engine.

- Validated HIGH and CRITICAL
  risk classifications.

- Developed an integrated security
  alert enrichment pipeline.

- Generated structured JSONL
  security records.

- Implemented automated P2
  incident prioritization.

- Generated structured incident
  JSON records.

- Maintained a centralized CSV
  incident register.

- Validated SHA-256 cryptographic
  evidence integrity.

- Documented a comprehensive SOC
  incident investigation.

- Established a foundation for
  advanced SOAR-style automation.

## 32. Skills Demonstrated

### Security Operations

- SOC monitoring
- SIEM administration
- Security alert triage
- Authentication investigations
- Incident prioritization
- Security incident management
- Investigation reporting

### Threat Hunting and Intelligence

- MITRE ATT&CK classification
- Credential access investigation
- Threat behavior analysis
- IP reputation intelligence
- Asset correlation
- Detection engineering
- Contextual risk assessment

### Security Automation

- Python programming
- REST API integration
- JSON processing
- JSONL processing
- CSV data management
- Modular software development
- Python troubleshooting
- Security workflow automation

### Digital Forensics

- Digital evidence integrity
- SHA-256 hashing
- Evidence preservation concepts
- Chain of custody principles
- Security event examination
- Forensic documentation

### Infrastructure and Networking

- VMware ESXi
- Windows Server
- Active Directory
- Windows 11
- Linux administration
- DNS troubleshooting
- Network addressing
- Kerberos authentication
- Enterprise infrastructure monitoring

## 33. Career Applications

The laboratory project demonstrates
practical capabilities relevant to:

- SOC Analyst
- Cyber Threat Hunter
- Cybersecurity Analyst
- SIEM Engineer
- Detection Engineer
- Security Automation Engineer
- Incident Response Analyst
- Digital Forensics Analyst
- Cyber Threat Intelligence Analyst
- Network Security Engineer
- Cybersecurity Consultant
- SOAR Engineer

The project represents independent
hands-on laboratory experience rather
than production enterprise employment.

## 34. Supporting Evidence

Original source code, screenshots,
and sanitized security records will
be added following review.

Planned supporting materials include:

- VMware ESXi infrastructure screenshots.
- Active Directory configuration screenshots.
- Windows domain integration evidence.
- Wazuh agent monitoring screenshots.
- Custom detection rule configuration.
- Authentication detection results.
- MITRE ATT&CK enrichment output.
- AbuseIPDB integration source code.
- Python risk-scoring source code.
- Risk-scoring validation output.
- Enriched security records.
- Incident JSON records.
- Centralized incident register.
- SHA-256 verification results.
- Security investigation screenshots.

## 35. Project Limitations

- Testing was conducted within an
  independent cybersecurity laboratory.

- The documented incident originated
  from authorized authentication testing.

- One registered incident was observed
  during the documented validation.

- Original evidence exports require
  retrieval and sanitization.

- Exact detection thresholds require
  original configuration verification.

- Complete risk-scoring thresholds
  require source-code verification.

- Continuous unattended automation
  requires additional validation.

- Enterprise-scale performance testing
  has not been performed.

- Formal SOC performance metrics
  have not been established.

- Formal chain of custody documentation
  remains a future objective.

- Automated containment and remediation
  have not been implemented.

- Formal incident closure was not performed.

## 36. Final Project Outcome

Successfully designed, implemented,
and validated an integrated enterprise
SOC/SIEM laboratory environment.

The project demonstrated the progression
from virtualized infrastructure and
identity management to centralized
security monitoring, custom detection
engineering, threat intelligence,
contextual risk assessment, automated
alert enrichment, incident registration,
and digital evidence integrity validation.

The documented authentication investigation
successfully generated a HIGH-risk
security record with a risk score
of 60 and a P2 incident priority.

The incident management framework
successfully registered the resulting
security incident within a centralized
incident register.

The project establishes a practical
foundation for continued development
in cyber threat hunting, security
operations, digital forensics,
incident response, detection engineering,
and security automation.

## 37. Complete Project Documentation

| Phase | Project Documentation |
|---|---|
| 01 | [VMware ESXi Deployment](01-esxi-deployment.md) |
| 02 | [Active Directory Deployment](02-active-directory.md) |
| 03 | [Windows Domain Integration](03-windows-domain-integration.md) |
| 04 | [Wazuh SIEM Deployment](04-wazuh-deployment.md) |
| 05 | [Endpoint Security Monitoring](05-endpoint-monitoring.md) |
| 06 | [Custom Detection Engineering](06-custom-detection-rules.md) |
| 07 | [Kerberos Brute-Force Investigation](07-kerberos-brute-force-investigation.md) |
| 08 | [Wazuh Service Recovery](08-wazuh-service-recovery.md) |
| 09 | [MITRE ATT&CK Integration](09-mitre-attack-integration.md) |
| 10 | [Threat Intelligence Integration](10-threat-intelligence-integration.md) |
| 11 | [Automated Risk Scoring](11-automated-risk-scoring.md) |
| 12 | [Automated Alert Enrichment](12-automated-alert-enrichment.md) |
| 13 | [Automated Incident Tracking](13-automated-incident-tracking.md) |
| 14 | [Digital Evidence Integrity](14-digital-evidence-integrity.md) |
| 15 | [SOC Incident Investigation](15-soc-incident-investigation.md) |

## 38. References

- Wazuh Documentation:
  https://documentation.wazuh.com/

- MITRE ATT&CK:
  https://attack.mitre.org/

- MITRE ATT&CK T1110:
  https://attack.mitre.org/techniques/T1110/

- AbuseIPDB:
  https://www.abuseipdb.com/

- AbuseIPDB API Documentation:
  https://docs.abuseipdb.com/

- NIST Incident Response:
  https://csrc.nist.gov/pubs/sp/800/61/r3/final

- NIST Digital Forensics:
  https://csrc.nist.gov/pubs/sp/800/86/final

- NIST Secure Hash Standard:
  https://csrc.nist.gov/pubs/fips/180-4/upd1/final

- Microsoft Windows Security Auditing:
  https://learn.microsoft.com/en-us/windows/security/

- Python Documentation:
  https://docs.python.org/3/

---

## Author

**De'Angelo Dotson**

Cybersecurity | Network Engineering | Cyber Threat Hunting |
Security Operations | Digital Forensics | Security Automation

**Project:** DotsonLab Enterprise SOC/SIEM Home Lab

**Environment:** Independent Cybersecurity Laboratory

**LinkedIn:** https://www.linkedin.com/in/deangelodotson/

**GitHub:** https://github.com/deangelodotson-droid

---

**Project Documentation Status: Complete**

**Laboratory Development Status: Ongoing**

**Supporting Evidence Publication: Pending**
