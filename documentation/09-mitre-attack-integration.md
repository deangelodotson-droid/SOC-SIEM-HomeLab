# Phase 09 — MITRE ATT&CK Framework Integration and Automated Threat Classification

![Status](https://img.shields.io/badge/Status-Completed-success)
![Framework](https://img.shields.io/badge/Framework-MITRE%20ATT%26CK-red)
![Language](https://img.shields.io/badge/Language-Python-blue)
![SIEM](https://img.shields.io/badge/SIEM-Wazuh-orange)
![Category](https://img.shields.io/badge/Category-Threat%20Hunting-purple)
![Technique](https://img.shields.io/badge/Technique-T1110-red)
![Automation](https://img.shields.io/badge/Security-Automated%20Enrichment-green)

## Executive Summary

Developed and integrated a Python-based MITRE ATT&CK
enrichment capability within the DotsonLab enterprise
SOC environment.

The project extends raw Wazuh security alerts with
structured adversary behavior classifications,
detection confidence, threat context, and recommended
investigation procedures.

Custom Wazuh detection rule 100101 was mapped to
MITRE ATT&CK technique T1110 — Brute Force, under
the Credential Access tactic.

The enrichment capability was subsequently integrated
with automated risk scoring, security alert processing,
investigation recommendations, and incident tracking.

This project demonstrates practical experience
applying adversary behavior frameworks to security
operations and automated threat analysis.

## Project Objectives

- Integrate MITRE ATT&CK into SIEM investigations.
- Develop Python-based threat classification.
- Map custom detection rules to adversary techniques.
- Identify relevant adversary tactics.
- Assign detection confidence classifications.
- Generate actionable investigation recommendations.
- Standardize security alert context.
- Integrate threat classification with risk scoring.
- Support automated incident prioritization.
- Establish a foundation for behavior-based threat hunting.
- Develop reusable security automation components.

## Technologies Utilized

| Technology | Purpose |
|---|---|
| MITRE ATT&CK | Adversary behavior classification |
| Python 3 | Security automation |
| Wazuh SIEM | Security alert generation |
| JSON | Structured alert representation |
| jq | Security data analysis |
| Linux | Automation hosting environment |
| Bash | Script execution and validation |
| Active Directory | Identity security telemetry |
| Kerberos | Authentication activity |
| VMware ESXi | Virtualized security infrastructure |
| AbuseIPDB | Complementary IP reputation enrichment |
| GitHub | Technical documentation and version control |

## Understanding MITRE ATT&CK

MITRE ATT&CK is a knowledge base of adversary
tactics and techniques based on observed
real-world adversary behavior.

The framework provides a standardized language
for describing how adversaries operate and
supports security monitoring, detection engineering,
threat hunting, and incident response.

### Tactics

Tactics describe the objective an adversary
is attempting to achieve.

Examples include:

- Initial Access
- Execution
- Persistence
- Privilege Escalation
- Defense Evasion
- Credential Access
- Discovery
- Lateral Movement
- Collection
- Command and Control
- Exfiltration
- Impact

### Techniques

Techniques describe the methods adversaries
may use to accomplish their objectives.

### Sub-Techniques

Sub-techniques provide more specific descriptions
of adversary behavior within a parent technique.

MITRE ATT&CK classification provides behavioral
context but does not independently establish
that an alert represents malicious activity.

## Security Automation Architecture

```mermaid
flowchart TD
    A["Windows Security Telemetry"] --> B["Wazuh SIEM"]
    B --> C["Custom Detection Rule 100101"]
    C --> D["JSON Security Alert"]
    D --> E["Python Enrichment Engine"]
    E --> F["MITRE ATT&CK Mapping"]
    E --> G["Asset Identification"]
    E --> H["IP Reputation Analysis"]
    F --> I["T1110 - Brute Force"]
    I --> J["Credential Access"]
    J --> K["Investigation Recommendations"]
    F --> L["Risk Scoring Engine"]
    G --> L
    H --> L
    L --> M["Incident Prioritization"]
    K --> N["SOC Investigation"]
    M --> O["Incident Tracking"]
    O --> N
```

## Development Environment

| Component | Configuration |
|---|---|
| Automation Host | WAZUH01 |
| Programming Language | Python 3 |
| Operating System | Linux |
| SIEM Platform | Wazuh |
| Data Format | JSON |
| Environment | SOC-HOMELAB |
| Primary Detection | Rule 100101 |
| Threat Framework | MITRE ATT&CK Enterprise |

## Security Automation Project Structure

Relevant project components include:

```text
soc-automation/
└── threat-intelligence/
    ├── scripts/
    │   ├── mitre_enrichment.py
    │   ├── investigation_recommendations.py
    │   ├── risk_scoring.py
    │   ├── soc_enrichment.py
    │   └── incident_tracker.py
    ├── logs/
    │   └── enriched_alerts.jsonl
    └── incidents/
        └── incident_register.csv
```

This structure represents the relevant components
of the laboratory automation project.

Additional files and supporting configurations
may exist within the original environment.

## MITRE ATT&CK Enrichment Module

### Script Name

```text
mitre_enrichment.py
```

### Module Purpose

The MITRE enrichment module associates security
detection rules with structured threat behavior
classifications.

The module provides contextual information
that can be utilized by downstream security
automation components.

### Functional Responsibilities

- Accept a security detection rule identifier.
- Identify the associated MITRE ATT&CK technique.
- Return the technique name.
- Identify the associated adversary tactic.
- Provide detection confidence information.
- Supply context for downstream risk assessment.
- Support automated investigation recommendations.

## Detection Rule Mapping

| Attribute | Configuration |
|---|---|
| Wazuh Rule ID | 100101 |
| Rule Severity | 10 |
| Detection Category | Authentication Security |
| Detection Behavior | Repeated Kerberos Authentication Failures |
| Correlation Window | 60 Seconds |
| MITRE Technique ID | T1110 |
| Technique Name | Brute Force |
| MITRE Tactic ID | TA0006 |
| Tactic Name | Credential Access |
| Detection Confidence | MEDIUM |
| Validation Status | Successfully Tested |

The exact original XML correlation threshold
will be documented following verification
of the deployed detection rule.

## MITRE ATT&CK Technique Analysis

### T1110 — Brute Force

Brute-force behavior involves attempts to
obtain valid credentials through systematic
or repeated authentication attempts.

Potential objectives include:

- Obtaining access to user accounts.
- Compromising privileged identities.
- Accessing restricted systems.
- Establishing unauthorized access.
- Supporting subsequent adversary activity.

### TA0006 — Credential Access

Credential Access describes adversary objectives
associated with obtaining account credentials
or other authentication material.

The DotsonLab detection focuses on repeated
authentication failures that may indicate
credential guessing behavior.

The laboratory activity was authorized and
does not establish a real-world compromise.

## Related MITRE ATT&CK Sub-Techniques

| Technique ID | Technique Name | Project Status |
|---|---|---|
| T1110.001 | Password Guessing | Related investigation opportunity |
| T1110.002 | Password Cracking | Future detection opportunity |
| T1110.003 | Password Spraying | Planned |
| T1110.004 | Credential Stuffing | Planned |

The implemented detection maps to the parent
T1110 technique.

Additional telemetry and detection logic would
be required to distinguish specific sub-techniques
with sufficient confidence.

## Representative Python Mapping Implementation

The following example illustrates the functional
design of a rule-to-technique mapping module.

It is a reconstructed implementation example,
not a verbatim copy of the original laboratory script.

```python
MITRE_RULE_MAP = {
    "100101": {
        "technique_id": "T1110",
        "technique_name": "Brute Force",
        "tactic_id": "TA0006",
        "tactic": "Credential Access",
        "confidence": "MEDIUM"
    }
}


def enrich_rule(rule_id):
    return MITRE_RULE_MAP.get(
        str(rule_id),
        {
            "technique_id": None,
            "technique_name": "Unmapped",
            "tactic_id": None,
            "tactic": "Unknown",
            "confidence": "UNKNOWN"
        }
    ).copy()
```

### Design Considerations

- Normalize detection rule identifiers.
- Return consistent structured data.
- Handle unknown detection rules.
- Avoid assigning unsupported threat classifications.
- Support future detection rule expansion.
- Maintain separation between detection logic
  and threat classification logic.

The original implementation will be published
separately after source-code review and sanitization.

## Automated Investigation Recommendations

### Script Name

```text
investigation_recommendations.py
```

### Module Purpose

The investigation recommendation module
provides analysts with actionable investigative
steps based on the detected security behavior.

This capability supports standardized alert
triage and reduces repetitive manual analysis.

## Observed Investigation Recommendations

The authentication detection generated
investigation recommendations associated
with credential abuse.

Recommended activities included:

1. Identify the source workstation.
2. Review authentication failures.
3. Investigate the affected user account.
4. Check Windows Event ID 4740 for account lockouts.
5. Investigate whether successful authentication
   followed repeated failures.
6. Determine whether the activity was authorized.
7. Investigate authentication activity associated
   with the identified source IP address.
8. Escalate suspicious activity when supported
   by the available evidence.

Internal source IP addresses have been excluded
from this public documentation.

## Windows Authentication Telemetry Reference

| Event ID | Description | Investigation Purpose |
|---|---|---|
| 4624 | Successful logon | Identify successful authentication |
| 4625 | Failed logon | Investigate invalid credentials |
| 4740 | Account locked out | Investigate account security controls |
| 4768 | Kerberos TGT requested | Review authentication requests |
| 4769 | Kerberos service ticket requested | Review service access |
| 4771 | Kerberos pre-authentication failed | Investigate Kerberos failures |
| 4776 | Credential validation attempted | Investigate NTLM authentication |

These events provide relevant investigation
context and are not all direct conditions
of custom detection rule 100101.

## Automated Classification Workflow

```mermaid
flowchart TD
    A["Receive Security Alert"] --> B["Extract Rule ID"]
    B --> C["Query MITRE Mapping"]
    C --> D{"Rule Mapping Exists?"}
    D -->|Yes| E["Assign Technique and Tactic"]
    D -->|No| F["Mark as Unmapped"]
    E --> G["Assign Detection Confidence"]
    F --> H["Flag for Analyst Review"]
    G --> I["Generate Investigation Recommendations"]
    I --> J["Apply Contextual Risk Scoring"]
    J --> K["Assign Incident Priority"]
    K --> L["Create Enriched Alert"]
    L --> M["Incident Registration"]
```

## Integration with Risk Scoring

The MITRE ATT&CK enrichment capability
was integrated with the DotsonLab Python
risk-scoring framework.

Relevant risk-scoring inputs included:

- Wazuh detection severity.
- Asset criticality.
- Detection confidence.
- IP reputation context.

MITRE ATT&CK classification provides
behavioral context, while detection
confidence contributes to the custom
risk assessment.

## Observed Risk-Scoring Validation

The following command format was used
during laboratory risk-scoring testing.

```bash
python3 risk_scoring.py 100101 10 <SOURCE_IP>
```

Replace the source IP placeholder with an
appropriate authorized laboratory address.

### Observed Classification Results

| Attribute | Observed Value |
|---|---|
| Detection Rule | 100101 |
| Rule Severity | 10 |
| Source Asset | WIN11-01 |
| Asset Role | Domain-Joined Workstation |
| Asset Criticality | MEDIUM |
| MITRE Technique | T1110 |
| Technique Name | Brute Force |
| MITRE Tactic | Credential Access |
| Detection Confidence | MEDIUM |
| Risk Score | 60 |
| Risk Level | HIGH |
| Incident Priority | P2 |

The risk score and incident priority are
outputs of the custom laboratory framework,
not severity values assigned by MITRE ATT&CK.

## Representative Enriched Alert

The following JSON illustrates the observed
classification and risk assessment values.

Field organization has been simplified for
public documentation.

```json
{
  "rule_id": "100101",
  "rule_level": 10,
  "source_asset": "WIN11-01",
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

This example is a sanitized reconstruction
rather than an unmodified exported alert.

## Integration with Security Alert Processing

The MITRE enrichment capability was
incorporated into the broader security
automation workflow.

### Relevant Automation Components

| Component | Responsibility |
|---|---|
| mitre_enrichment.py | Threat behavior classification |
| investigation_recommendations.py | Analyst investigation guidance |
| risk_scoring.py | Contextual risk assessment |
| soc_enrichment.py | Security alert processing and enrichment |
| incident_tracker.py | Incident register management |

The modular design separates threat
classification, risk assessment, alert
processing, and incident management.

## Python Module Validation

The following commands provide representative
procedures for validating the Python modules.

### Validate Python Syntax

```bash
python3 -m py_compile mitre_enrichment.py
```

```bash
python3 -m py_compile investigation_recommendations.py
```

### Validate Rule Mapping

For the representative implementation shown
in this documentation:

```bash
python3 -c \
'from mitre_enrichment import enrich_rule; print(enrich_rule("100101"))'
```

### Validate Unknown Rule Handling

```bash
python3 -c \
'from mitre_enrichment import enrich_rule; print(enrich_rule("999999"))'
```

Unknown-rule testing is a recommended
validation procedure and is not independently
confirmed in the retained historical results.

## Detection Confidence Classification

Detection confidence describes the degree
of confidence assigned to a detection
classification within the custom framework.

| Confidence | Interpretation |
|---|---|
| LOW | Limited confidence in detection context |
| MEDIUM | Relevant suspicious behavior requiring investigation |
| HIGH | Stronger evidence supporting the detection classification |
| UNKNOWN | Insufficient classification information |

These descriptions explain the intended
laboratory confidence model.

They are not official MITRE ATT&CK
confidence classifications.

The authentication detection was assigned
MEDIUM confidence.

## Threat Classification Versus Risk Assessment

| Concept | Purpose |
|---|---|
| Detection Severity | Indicates the configured alert importance |
| MITRE Technique | Describes associated adversary behavior |
| MITRE Tactic | Describes the associated adversary objective |
| Detection Confidence | Expresses confidence in the classification |
| Asset Criticality | Describes the importance of the affected system |
| Risk Score | Combines contextual security factors |
| Incident Priority | Supports investigation prioritization |

Separating these concepts prevents
incorrect assumptions that a MITRE
technique identifier independently
determines incident severity.

## SOC Analyst Investigation Workflow

```mermaid
flowchart LR
    A["Raw Wazuh Alert"] --> B["Threat Classification"]
    B --> C["MITRE ATT&CK Context"]
    C --> D["Investigation Recommendations"]
    D --> E["Risk Assessment"]
    E --> F["Incident Prioritization"]
    F --> G["Analyst Triage"]
    G --> H["Threat-Hunting Investigation"]
    H --> I["Document Findings"]
```

## Validation Results

| Validation Activity | Result |
|---|---|
| Custom rule 100101 classification | Successful |
| T1110 technique mapping | Successful |
| Credential Access tactic mapping | Successful |
| Detection confidence assignment | MEDIUM |
| Investigation recommendation generation | Successful |
| Risk-scoring integration | Successful |
| Enriched alert generation | Successful |
| P2 incident prioritization | Successful |
| Incident registration | Successful |
| Unknown-rule regression testing | Recommended |
| Comprehensive ATT&CK coverage assessment | Planned |
| Automated ATT&CK dataset synchronization | Planned |

## Threat-Hunting Benefits

The MITRE ATT&CK integration provides
several benefits to security operations.

### Standardized Threat Classification

Associates security alerts with a recognized
adversary behavior framework.

### Improved Investigation Context

Provides analysts with additional information
about the behavior associated with a detection.

### Repeatable Investigation Procedures

Supports consistent investigation recommendations
for similar security alerts.

### Risk-Based Prioritization

Allows threat classification and confidence
to support contextual risk assessment.

### Detection Coverage Development

Establishes a foundation for identifying
future detection engineering opportunities.

### Security Automation

Reduces repetitive manual classification
and supports automated alert processing.

## Proposed Detection Coverage Roadmap

| Technique ID | Technique | Status |
|---|---|---|
| T1110 | Brute Force | Validated mapping |
| T1110.003 | Password Spraying | Planned |
| T1078 | Valid Accounts | Planned |
| T1059.001 | PowerShell | Planned |
| T1087 | Account Discovery | Planned |
| T1046 | Network Service Discovery | Planned |
| T1098 | Account Manipulation | Planned |
| T1021.001 | Remote Desktop Protocol | Planned |
| T1021.002 | SMB/Windows Admin Shares | Planned |
| T1547.001 | Registry Run Keys / Startup Folder | Planned |
| T1003 | OS Credential Dumping | Planned |
| T1071 | Application Layer Protocol | Planned |
| T1041 | Exfiltration Over C2 Channel | Planned |

Planned mappings represent future research
and detection engineering objectives.

They do not represent currently validated
detection coverage.

## Security and Privacy Considerations

- Protect API credentials and authentication tokens.
- Exclude sensitive network addressing.
- Sanitize exported security alerts.
- Avoid publishing real user credentials.
- Maintain controlled laboratory testing.
- Validate classifications before escalation.
- Distinguish suspicious behavior from confirmed compromise.
- Review threat intelligence before assigning attribution.

## Technical Accomplishments

- Developed Python-based MITRE ATT&CK enrichment.
- Mapped custom Wazuh detection rule 100101.
- Implemented T1110 Brute Force classification.
- Associated authentication activity with Credential Access.
- Assigned detection confidence information.
- Generated automated investigation recommendations.
- Integrated threat classification with risk scoring.
- Supported structured security alert enrichment.
- Validated HIGH risk and P2 incident prioritization.
- Integrated threat context with incident registration.
- Established reusable security automation components.
- Developed a roadmap for expanded detection coverage.

## Skills Demonstrated

- MITRE ATT&CK framework application
- Cyber threat hunting
- Adversary behavior classification
- Detection engineering
- Python programming
- Security automation
- SIEM alert enrichment
- Threat intelligence integration
- Windows authentication analysis
- Credential abuse investigation
- Structured JSON processing
- Risk assessment
- Incident prioritization
- Modular software development
- SOC investigation methodology
- Technical documentation

## Supporting Evidence

Original source code, screenshots, and sanitized
validation records will be added when available.

Planned evidence includes:

- MITRE enrichment Python module.
- Investigation recommendation module.
- Successful rule classification output.
- T1110 technique mapping.
- Detection confidence output.
- Python risk-scoring validation.
- Enriched JSON security alerts.
- P2 investigation recommendations.
- Automated incident registration.
- GitHub source-code repository.

## Project Limitations

- Current validated mapping focuses on rule 100101.
- Full MITRE ATT&CK coverage has not been implemented.
- Automated synchronization with ATT&CK datasets
  has not been established.
- Detection confidence values are custom classifications.
- Formal classification accuracy testing remains planned.
- MITRE mapping does not independently establish compromise.
- Original source code requires review before publication.
- Specific brute-force sub-techniques have not been
  independently established by the detection.

## Project Outcome

Successfully integrated MITRE ATT&CK threat
classification into the DotsonLab security
automation environment.

The project demonstrated the ability to transform
raw SIEM detections into structured threat behavior
classifications, actionable investigation guidance,
and contextual security risk assessments.

This capability provides a foundation for advanced
cyber threat hunting, detection engineering,
automated SOC operations, and intelligence-driven
security investigations.

## Future Development

- Automated MITRE ATT&CK dataset integration.
- STIX 2.1 threat intelligence processing.
- TAXII-based intelligence ingestion.
- ATT&CK Navigator coverage visualization.
- Expanded custom detection mappings.
- Sigma rule integration.
- Microsoft Sentinel analytics integration.
- KQL-based threat-hunting queries.
- Automated detection coverage assessments.
- Threat intelligence-driven hypothesis generation.
- Detection-as-code development.
- Automated classification regression testing.
- Threat-informed defense engineering.

## References

- MITRE ATT&CK:
  https://attack.mitre.org/

- T1110 — Brute Force:
  https://attack.mitre.org/techniques/T1110/

- TA0006 — Credential Access:
  https://attack.mitre.org/tactics/TA0006/

- MITRE ATT&CK Navigator:
  https://mitre-attack.github.io/attack-navigator/

- Wazuh Documentation:
  https://documentation.wazuh.com/

## Next Phase

Threat Intelligence Integration and Automated
IP Reputation Analysis Using AbuseIPDB.

---

Author: De'Angelo Dotson

Project: DotsonLab Enterprise SOC/SIEM Home Lab

Environment: Independent Cybersecurity Laboratory

Classification: Threat Hunting and Security Automation
