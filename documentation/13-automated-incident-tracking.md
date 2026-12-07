# Phase 13 — Automated Security Incident Tracking and Incident Management Framework

![Status](https://img.shields.io/badge/Status-Completed-success)
![Language](https://img.shields.io/badge/Language-Python-blue)
![Category](https://img.shields.io/badge/Category-Incident%20Response-red)
![SIEM](https://img.shields.io/badge/SIEM-Wazuh-orange)
![Framework](https://img.shields.io/badge/Framework-MITRE%20ATT%26CK-red)
![Data](https://img.shields.io/badge/Data-JSON%20%7C%20CSV-yellow)
![Automation](https://img.shields.io/badge/Security-Incident%20Management-green)
![Priority](https://img.shields.io/badge/Incident-P2-orange)

## Executive Summary

Developed and validated an automated security
incident tracking framework within the DotsonLab
enterprise SOC environment.

The framework extends the existing Python-based
security alert enrichment pipeline by converting
enriched security detections into structured
incident records.

Security incidents are assigned unique identifiers,
creation timestamps, investigation priorities,
risk classifications, and incident status values.

Individual incident records are maintained in
JSON format, while a centralized CSV incident
register provides an overview of tracked incidents.

Successful laboratory testing resulted in the
creation and registration of incident
INC-20261123-8CF32ED1, associated with a custom
Kerberos authentication security detection.

The incident received a risk score of 60,
a HIGH risk classification, and a P2
investigation priority.

This project establishes a foundation for
automated SOC case management, incident response,
security orchestration, and investigation tracking.

## Project Objectives

- Develop automated security incident tracking.
- Integrate enriched SIEM security alerts.
- Generate unique incident identifiers.
- Maintain structured incident records.
- Record incident creation timestamps.
- Preserve relevant security investigation context.
- Incorporate contextual risk assessments.
- Assign investigation priorities.
- Track incident status.
- Support analyst assignment.
- Maintain a centralized incident register.
- Validate incident registration functionality.
- Establish a foundation for incident lifecycle management.
- Support future automated response workflows.

## Technologies Utilized

| Technology | Purpose |
|---|---|
| Python 3 | Incident management automation |
| Wazuh SIEM | Security alert generation |
| MITRE ATT&CK | Threat behavior classification |
| AbuseIPDB | IP reputation intelligence |
| JSON | Individual incident records |
| JSONL | Enriched security alert storage |
| CSV | Centralized incident register |
| Linux | Automation hosting environment |
| Bash | Script execution and administration |
| jq | Structured incident analysis |
| Active Directory | Authentication security telemetry |
| Kerberos | Authentication investigation |
| VMware ESXi | Virtualized infrastructure |
| GitHub | Technical documentation |

## Development Environment

| Component | Configuration |
|---|---|
| Automation Host | WAZUH01 |
| Operating System | Linux |
| Programming Language | Python 3 |
| Primary Script | incident_tracker.py |
| SIEM Platform | Wazuh |
| Input Format | Enriched JSON security records |
| Incident Storage | JSON |
| Incident Register | CSV |
| Environment | SOC-HOMELAB |
| Primary Detection | Rule 100101 |

## Security Incident Management Concepts

Security incident management provides a
structured approach to documenting,
prioritizing, investigating, and resolving
potential security incidents.

A security alert represents detected activity
that may require investigation.

A security incident record provides a mechanism
for tracking that activity throughout the
investigation process.

Creating an incident record does not
independently establish that malicious
activity or compromise has occurred.

The DotsonLab incident tracking framework
supports the transition from automated
security detection to structured investigation.

## Security Incident Management Architecture

```mermaid
flowchart TD
    A["Windows Security Telemetry"] --> B["Wazuh SIEM"]
    B --> C["Custom Detection Rule 100101"]
    C --> D["Raw Security Alert"]
    D --> E["Python Alert Enrichment"]
    E --> F["MITRE ATT&CK Classification"]
    E --> G["Asset Identification"]
    E --> H["AbuseIPDB Intelligence"]
    F --> I["Contextual Risk Scoring"]
    G --> I
    H --> I
    I --> J["Incident Prioritization"]
    J --> K["Enriched JSONL Record"]
    K --> L["Incident Tracking Framework"]
    L --> M["Individual Incident JSON"]
    L --> N["Centralized CSV Register"]
    M --> O["SOC Analyst Investigation"]
    N --> O
    O --> P["Incident Lifecycle Management"]
```

The diagram illustrates the functional
architecture of the security automation
framework, including planned lifecycle
management capabilities.

## Security Automation Project Structure

```text
soc-automation/
└── threat-intelligence/
    ├── scripts/
    │   ├── soc_enrichment.py
    │   ├── mitre_enrichment.py
    │   ├── investigation_recommendations.py
    │   ├── risk_scoring.py
    │   └── incident_tracker.py
    ├── logs/
    │   └── enriched_alerts.jsonl
    └── incidents/
        ├── INC-20261123-8CF32ED1.json
        └── incident_register.csv
```

The directory structure represents relevant
components of the implemented laboratory
security automation framework.

## Primary Incident Tracking Module

### Script Name

```text
incident_tracker.py
```

### Script Location

```text
~/soc-automation/threat-intelligence/scripts/
```

### Incident Storage Directory

```text
~/soc-automation/threat-intelligence/incidents/
```

### Centralized Incident Register

```text
incident_register.csv
```

## Incident Tracking Framework Responsibilities

The incident management framework supports:

- Structured incident registration.
- Unique incident identification.
- Incident creation timestamp recording.
- Detection rule identification.
- Source IP documentation.
- Target account documentation.
- Contextual risk score preservation.
- Risk classification.
- Incident priority tracking.
- Incident status tracking.
- Analyst assignment fields.
- Centralized incident register maintenance.

The incident tracker maintains the centralized
register using the available incident records.

The exact division of incident creation
responsibilities between individual Python
modules requires original source-code review.

## Incident Identification

Each tracked incident requires an identifier
that can be used to reference investigation
records and supporting evidence.

### Observed Incident Identifier

```text
INC-20261123-8CF32ED1
```

### Identifier Structure

| Component | Value |
|---|---|
| Incident Prefix | INC |
| Date Component | 20261123 |
| Unique Identifier Component | 8CF32ED1 |

The observed identifier contains an incident
prefix, a date component, and an identifier
suffix.

The exact original identifier generation
algorithm requires source-code verification.

## Representative Incident ID Generation

The following example illustrates one approach
to generating identifiers in the observed format.

It is not a verbatim copy of the original
laboratory implementation.

```python
from datetime import datetime, timezone
from uuid import uuid4


def generate_incident_id():
    date_component = datetime.now(
        timezone.utc
    ).strftime("%Y%m%d")

    unique_component = uuid4().hex[:8].upper()

    return f"INC-{date_component}-{unique_component}"
```

This example provides a readable incident
identifier using a UTC date and a shortened
UUID component.

Production implementations should enforce
identifier uniqueness and handle collisions.

## Incident Record Schema

The incident register contains structured
fields that support investigation tracking.

| Field | Purpose |
|---|---|
| incident_id | Unique incident reference |
| created_at | Incident creation timestamp |
| status | Current investigation status |
| assigned_analyst | Analyst responsible for investigation |
| rule_id | Originating detection rule |
| source_ip | Source address associated with the alert |
| target_account | Account associated with the activity |
| risk_score | Contextual numerical risk assessment |
| risk_level | Security risk classification |
| incident_priority | Investigation priority |

These fields were observed within the
laboratory incident register.

## Observed Security Incident

### Incident Overview

| Attribute | Observed Value |
|---|---|
| Incident ID | INC-20261123-8CF32ED1 |
| Incident Date | November 23, 2026 |
| Incident Status | OPEN |
| Assigned Analyst | Unassigned |
| Detection Rule | 100101 |
| Target Account | siemtest |
| Risk Score | 60 |
| Risk Classification | HIGH |
| Incident Priority | P2 |
| Environment | SOC-HOMELAB |

### Associated Investigation Context

| Attribute | Value |
|---|---|
| Detection Category | Authentication Security |
| Detection Behavior | Repeated Kerberos Authentication Failures |
| Source Asset | WIN11-01 |
| Asset Role | Domain-Joined Workstation |
| Asset Criticality | MEDIUM |
| MITRE Technique | T1110 |
| Technique Name | Brute Force |
| MITRE Tactic | Credential Access |
| Detection Confidence | MEDIUM |

The incident was generated through
authorized laboratory testing.

The HIGH risk classification and P2
priority reflect the custom risk-scoring
framework rather than a confirmed
unauthorized compromise.

## Representative Incident JSON Record

The following example reconstructs the
observed incident information.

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

The exact timestamp and internal source
address have been excluded from this
public example.

The record is a sanitized reconstruction
rather than an unmodified incident export.

## Centralized Incident Register

The incident tracking framework maintains
a CSV register containing structured
incident information.

### Register Location

```text
~/soc-automation/threat-intelligence/incidents/incident_register.csv
```

### Representative CSV Record

```csv
incident_id,created_at,status,assigned_analyst,rule_id,source_ip,target_account,risk_score,risk_level,incident_priority
INC-20261123-8CF32ED1,REDACTED,OPEN,,100101,REDACTED,siemtest,60,HIGH,P2
```

The example preserves the observed register
fields while excluding sensitive network
addressing and the exact timestamp.

## Incident Register Benefits

A centralized incident register supports:

- Incident inventory management.
- Investigation status tracking.
- Incident prioritization.
- Analyst assignment tracking.
- Historical incident review.
- Security reporting.
- Risk classification analysis.
- Incident auditing.
- Future security metrics development.
- Integration with external case management.

## Incident Registration Workflow

```mermaid
flowchart TD
    A["Enriched Security Alert"] --> B["Review Risk Assessment"]
    B --> C["Determine Incident Priority"]
    C --> D["Generate Incident Identifier"]
    D --> E["Record Creation Timestamp"]
    E --> F["Assign Initial OPEN Status"]
    F --> G["Create Incident JSON Record"]
    G --> H["Update CSV Incident Register"]
    H --> I["Validate Registered Incident"]
    I --> J["Available for Analyst Review"]
```

The workflow represents the functional
incident registration process.

Exact internal function calls and incident
creation thresholds require source-code
verification.

## Incident Tracking Execution

The incident tracker was executed within
the security automation project.

### Navigate to the Scripts Directory

```bash
cd ~/soc-automation/threat-intelligence/scripts
```

### Execute the Incident Tracker

```bash
python3 incident_tracker.py
```

### Observed Execution Result

```text
Incident register updated: 1 incidents.
```

This output confirmed that the centralized
incident register was successfully updated
with one tracked incident.

## Incident Record Validation

### Review the Incident Directory

```bash
cd ~/soc-automation/threat-intelligence/incidents
```

```bash
ls -lh
```

### Review the Individual Incident Record

```bash
jq . INC-20261123-8CF32ED1.json
```

### Review Selected Investigation Fields

```bash
jq '{
    incident_id,
    status,
    rule_id,
    target_account,
    risk_score,
    risk_level,
    incident_priority
}' INC-20261123-8CF32ED1.json
```

### Review the Centralized Incident Register

```bash
cat incident_register.csv
```

### Display the Incident Register as a Table

```bash
column -s, -t < incident_register.csv
```

The column command is suitable for simple
CSV records without embedded commas.

A dedicated CSV parser is recommended for
more complex records.

These commands provide representative
incident validation and analysis procedures.

## Representative Incident Register Implementation

The following Python example illustrates
how individual JSON incident records could
be consolidated into a centralized CSV register.

This example is reconstructed and does not
represent the original laboratory source code.

```python
import csv
import json
from pathlib import Path


INCIDENT_FIELDS = [
    "incident_id",
    "created_at",
    "status",
    "assigned_analyst",
    "rule_id",
    "source_ip",
    "target_account",
    "risk_score",
    "risk_level",
    "incident_priority"
]


def update_incident_register(directory):
    incident_dir = Path(directory)
    register_path = incident_dir / "incident_register.csv"

    records = []

    for incident_file in sorted(
        incident_dir.glob("INC-*.json")
    ):
        with incident_file.open(
            "r", encoding="utf-8"
        ) as source:

            incident = json.load(source)

            records.append({
                field: incident.get(field, "")
                for field in INCIDENT_FIELDS
            })

    temporary_path = register_path.with_suffix(".tmp")

    with temporary_path.open(
        "w", newline="", encoding="utf-8"
    ) as output:

        writer = csv.DictWriter(
            output,
            fieldnames=INCIDENT_FIELDS
        )

        writer.writeheader()
        writer.writerows(records)

    temporary_path.replace(register_path)

    return len(records)
```

### Implementation Design Considerations

- Preserve consistent incident field names.
- Maintain individual incident records.
- Consolidate records into a centralized register.
- Avoid unnecessary exposure of security data.
- Validate incident JSON structures.
- Handle malformed incident records.
- Detect duplicate incident identifiers.
- Preserve register integrity during updates.
- Implement appropriate file permissions.
- Support future incident lifecycle management.

The representative implementation uses a
temporary file before replacing the register.

Additional exception handling, concurrency
controls, and schema validation would be
required for production use.

## Integration with Contextual Risk Scoring

Incident prioritization incorporates the
custom Python risk-scoring framework
developed during previous project phases.

### Observed Risk Assessment

| Risk Component | Value |
|---|---|
| Wazuh Rule Severity | 10 |
| Asset Criticality | MEDIUM |
| Asset Criticality Points | 20 |
| Detection Confidence | MEDIUM |
| Detection Confidence Points | 15 |
| Final Risk Score | 60 |
| Risk Classification | HIGH |
| Incident Priority | P2 |

The incident tracking framework preserves
the resulting contextual risk assessment
for downstream investigation.

The exact native severity weighting formula
requires original source-code verification.

## Risk-Based Incident Prioritization

| Priority | Proposed Operational Meaning |
|---|---|
| P1 | Critical investigation requiring immediate attention |
| P2 | High-priority security investigation |
| P3 | Standard security investigation |
| P4 | Lower-priority review or monitoring |

The P2 priority was successfully observed
during laboratory testing.

The remaining priority descriptions represent
a proposed operational model and require
further implementation validation.

## Incident Lifecycle Management

A mature incident management framework
supports the progression of security
investigations through defined states.

### Proposed Incident Status Model

| Status | Description | Implementation Status |
|---|---|---|
| OPEN | Incident registered and awaiting investigation | Validated |
| ASSIGNED | Analyst assigned to the incident | Planned |
| IN_PROGRESS | Active investigation underway | Planned |
| ESCALATED | Additional expertise or authority required | Planned |
| CONTAINED | Identified threat contained | Planned |
| REMEDIATED | Identified security issue addressed | Planned |
| RESOLVED | Investigation and remediation completed | Planned |
| CLOSED | Incident formally closed | Planned |
| FALSE_POSITIVE | Detection determined not to represent a threat | Planned |

Only the OPEN status was independently
observed during the documented validation.

The additional lifecycle states represent
future incident management capabilities.

## Proposed Incident Lifecycle Workflow

```mermaid
flowchart TD
    A["Security Detection"] --> B["Incident Created"]
    B --> C["OPEN"]
    C --> D["ASSIGNED"]
    D --> E["IN_PROGRESS"]
    E --> F{"Malicious Activity Confirmed?"}
    F -->|No| G["Benign or False Positive Disposition"]
    G --> H["Document Findings"]
    F -->|Yes| I{"Escalation Required?"}
    I -->|Yes| J["ESCALATED"]
    I -->|No| K["CONTAINED"]
    J --> K
    K --> L["REMEDIATED"]
    L --> M["RESOLVED"]
    M --> H
    H --> N["CLOSED"]
    N --> O["Lessons Learned"]
```

This diagram represents a proposed future
incident response lifecycle.

Automated status transitions, containment,
remediation, and closure have not yet
been validated.

## Analyst Assignment

The incident register includes an
assigned_analyst field.

This provides a foundation for:

- Investigation ownership.
- Analyst accountability.
- Workload distribution.
- Incident handoff.
- Escalation management.
- Investigation progress tracking.

During laboratory validation, the
assigned_analyst field was blank.

This indicated that the incident had
not been assigned to an analyst within
the tracking framework.

Automated analyst assignment remains
a future development opportunity.

## Incident Investigation Recommendations

The security automation framework
generated investigation guidance
associated with the authentication
security detection.

Recommended activities included:

1. Identify the originating workstation.
2. Review authentication failure records.
3. Identify the affected user account.
4. Investigate Windows Event ID 4740.
5. Determine whether successful authentication
   followed repeated failures.
6. Determine whether the activity was authorized.
7. Investigate activity associated with the
   identified source IP address.
8. Escalate suspicious activity when supported
   by the available evidence.
9. Document investigation findings.
10. Determine the appropriate incident disposition.

The final documentation and disposition
steps represent recommended analyst actions.

## Security Incident Evidence Sources

| Evidence Source | Investigation Purpose |
|---|---|
| Wazuh Alerts | Original security detection |
| Windows Security Logs | Authentication activity |
| Active Directory | User and computer account context |
| Enriched JSONL Records | Contextual security information |
| MITRE ATT&CK Mapping | Threat behavior classification |
| Risk-Scoring Output | Incident prioritization |
| Incident JSON Record | Individual investigation record |
| CSV Incident Register | Centralized incident tracking |
| System Logs | Infrastructure and operational context |
| SHA-256 Hashes | Evidence integrity verification |

Evidence integrity verification is
documented in the subsequent project phase.

## Incident Response Framework Alignment

The project supports concepts associated
with structured incident response.

| Incident Response Capability | Project Status |
|---|---|
| Preparation | Laboratory security infrastructure established |
| Detection | Custom authentication detection validated |
| Analysis | Threat enrichment and risk scoring validated |
| Incident Registration | Validated |
| Investigation Guidance | Validated |
| Containment | Future development |
| Eradication | Future development |
| Recovery | Future incident response workflow |
| Post-Incident Review | Planned |

The framework demonstrates selected
incident response capabilities rather
than a complete operational incident
response program.

## Recommended Incident Management Controls

| Control | Security Benefit |
|---|---|
| Unique Incident Identifiers | Consistent incident referencing |
| UTC Timestamps | Reliable chronological analysis |
| Structured Incident Records | Consistent investigation data |
| Incident Register Backups | Recovery and historical preservation |
| Duplicate Incident Detection | Reduced redundant investigations |
| Analyst Assignment | Investigation accountability |
| Status Transition Validation | Consistent lifecycle management |
| Audit Logging | Traceable incident modifications |
| Evidence Integrity Hashing | Detection of evidence modification |
| Role-Based Access Control | Protection of sensitive incident data |
| Escalation Procedures | Appropriate investigation prioritization |
| Incident Closure Requirements | Documented investigation outcomes |

These controls represent recommended
improvements and are not all currently
implemented within the laboratory.

## Incident Deduplication Considerations

Repeated security alerts may represent
related activity rather than independent
security incidents.

Future incident correlation logic could
evaluate:

- Detection rule identifiers.
- Source IP addresses.
- Target accounts.
- Affected assets.
- MITRE ATT&CK classifications.
- Event timestamps.
- Existing OPEN incidents.
- Related authentication activity.

Deduplication should preserve relevant
security evidence while reducing
unnecessary duplicate case creation.

Automated incident deduplication has
not been independently validated.

## Incident Management Metrics

Future development may incorporate
operational SOC performance measurements.

| Metric | Purpose |
|---|---|
| Mean Time to Detect (MTTD) | Measure detection speed |
| Mean Time to Acknowledge (MTTA) | Measure analyst acknowledgment speed |
| Mean Time to Respond (MTTR) | Measure response speed |
| Mean Time to Contain (MTTC) | Measure containment speed |
| Open Incident Count | Monitor active investigations |
| Incident Aging | Identify overdue investigations |
| Priority Distribution | Review investigation workload |
| False Positive Rate | Evaluate detection quality |
| Incident Closure Rate | Measure investigation completion |
| Analyst Workload | Evaluate case assignment distribution |

These metrics represent future reporting
capabilities.

No formal SOC performance measurements
have been established from the current
single-incident validation.

## Security and Privacy Considerations

- Protect incident records from unauthorized access.
- Exclude authentication credentials from public records.
- Protect threat intelligence API keys.
- Sanitize internal network addresses.
- Preserve original security evidence.
- Maintain appropriate incident file permissions.
- Document incident modifications.
- Avoid unsupported malicious attribution.
- Require analyst review before containment.
- Maintain accurate investigation status.
- Protect sensitive user account information.
- Establish appropriate incident retention policies.

## Validation Results

| Validation Activity | Result |
|---|---|
| Python Incident Tracking Module | Implemented |
| Structured Incident JSON Record | Generated |
| Unique Incident Identifier | Observed |
| Incident Creation Timestamp Field | Observed |
| OPEN Incident Status | Validated |
| Analyst Assignment Field | Observed |
| Detection Rule Preservation | Validated |
| Target Account Preservation | Validated |
| Contextual Risk Score | 60 |
| Risk Classification | HIGH |
| Incident Priority | P2 |
| Centralized CSV Register | Generated |
| Incident Register Update | Successful |
| Registered Incident Count | 1 |
| Automated Analyst Assignment | Planned |
| Automated Status Transitions | Planned |
| Incident Deduplication | Requires Validation |
| Automated Containment | Not Implemented |
| Incident Closure Workflow | Planned |

## Technical Accomplishments

- Developed a Python-based security
  incident tracking framework.
- Integrated enriched security alerts
  with incident management.
- Generated a structured security
  incident record.
- Established unique incident identification.
- Preserved incident creation information.
- Implemented centralized CSV incident tracking.
- Maintained investigation status information.
- Incorporated analyst assignment fields.
- Preserved contextual risk assessments.
- Validated HIGH-risk incident classification.
- Validated P2 investigation prioritization.
- Successfully registered incident
  INC-20261123-8CF32ED1.
- Validated incident register generation.
- Established a foundation for automated
  security case management.
- Developed a proposed incident lifecycle model.
- Identified opportunities for incident
  correlation and automated response.

## Skills Demonstrated

- Security incident management
- Incident response methodology
- SOC operations
- Python programming
- Security automation
- JSON processing
- CSV data management
- SIEM alert investigation
- Cyber threat hunting
- Contextual risk assessment
- Incident prioritization
- Security case management
- Investigation documentation
- Security evidence management
- Linux administration
- Modular software development
- Security workflow design
- SOAR architecture concepts
- Technical documentation

## Supporting Evidence

Original source code, screenshots,
and sanitized security records will
be added when available.

Planned evidence includes:

- Original incident_tracker.py source code.
- Incident creation output.
- Unique incident identifier.
- Individual incident JSON record.
- Centralized CSV incident register.
- Successful incident tracker execution.
- Incident register update confirmation.
- OPEN incident status.
- HIGH risk classification.
- P2 incident prioritization.
- Enriched JSONL security records.
- MITRE ATT&CK classification output.
- Investigation recommendation output.
- Evidence integrity validation results.

## Project Limitations

- Current validation demonstrates one
  registered security incident.
- Original source code requires review
  before public release.
- Exact incident identifier generation
  logic requires verification.
- Incident creation thresholds require
  source-code verification.
- Automated analyst assignment has not
  been implemented or validated.
- Automated incident deduplication
  requires validation.
- Automated lifecycle transitions
  remain planned.
- Enterprise-scale incident management
  performance has not been evaluated.
- Formal SOC performance metrics have
  not been established.
- Automated containment and remediation
  remain future development objectives.
- The documented incident was generated
  through authorized laboratory testing.

## Project Outcome

Successfully developed and validated a
structured security incident tracking
framework within the DotsonLab enterprise
SOC environment.

The project demonstrated the ability to
convert enriched security detections into
trackable incident records containing
investigation status, contextual risk
assessments, and incident priorities.

Successful laboratory validation resulted
in the creation and registration of incident
INC-20261123-8CF32ED1.

The incident received a risk score of 60,
a HIGH risk classification, and a P2
investigation priority.

The centralized incident register was
successfully updated with one incident.

This capability establishes a foundation
for automated security case management,
incident response, risk-based SOC operations,
and advanced security orchestration.

## Future Development

- Automated incident correlation.
- Incident deduplication.
- Automated analyst assignment.
- Incident status transition management.
- Incident escalation workflows.
- Incident closure procedures.
- Investigation notes and activity history.
- Evidence attachment management.
- Automated SHA-256 evidence verification.
- SQLite or PostgreSQL incident storage.
- Web-based incident management dashboard.
- Role-based access control.
- Incident audit logging.
- SOC performance metrics.
- Automated incident reporting.
- Email and messaging notifications.
- TheHive case management integration.
- Shuffle SOAR integration.
- Microsoft Sentinel incident integration.
- Automated response playbooks.
- Analyst approval workflows.
- Controlled automated containment.

## References

- Wazuh Documentation:
  https://documentation.wazuh.com/

- MITRE ATT&CK:
  https://attack.mitre.org/

- NIST Incident Response:
  https://csrc.nist.gov/pubs/sp/800/61/r3/final

- Python JSON Documentation:
  https://docs.python.org/3/library/json.html

- Python CSV Documentation:
  https://docs.python.org/3/library/csv.html

- Python UUID Documentation:
  https://docs.python.org/3/library/uuid.html

## Next Phase

Digital Evidence Preservation, SHA-256 Hashing,
and Evidence Integrity Validation.

---

Author: De'Angelo Dotson

Project: DotsonLab Enterprise SOC/SIEM Home Lab

Environment: Independent Cybersecurity Laboratory

Classification: Incident Response and Security Automation
