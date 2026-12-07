# Phase 12 — Automated SOC Alert Enrichment and Security Event Processing Pipeline

![Status](https://img.shields.io/badge/Status-Completed-success)
![Language](https://img.shields.io/badge/Language-Python-blue)
![Category](https://img.shields.io/badge/Category-SOC%20Automation-red)
![SIEM](https://img.shields.io/badge/SIEM-Wazuh-orange)
![Framework](https://img.shields.io/badge/Framework-MITRE%20ATT%26CK-red)
![Intelligence](https://img.shields.io/badge/Intelligence-AbuseIPDB-purple)
![Data](https://img.shields.io/badge/Data-JSON%20%7C%20JSONL-yellow)
![Automation](https://img.shields.io/badge/Security-Alert%20Enrichment-green)

## Executive Summary

Developed and validated a Python-based automated
security alert enrichment pipeline within the
DotsonLab enterprise SOC environment.

The pipeline processes structured Wazuh security
alerts and incorporates additional investigative
context through internal asset identification,
MITRE ATT&CK classification, external threat
intelligence, contextual risk scoring, and
automated investigation recommendations.

Enriched security records are stored in JSONL
format to support structured analysis and
downstream incident management.

Successful laboratory testing demonstrated
the transformation of a custom authentication
security detection into an enriched HIGH-risk
security record with a P2 incident priority.

This project establishes a foundation for
automated SOC operations and capabilities
commonly associated with Security Orchestration,
Automation, and Response (SOAR).

## Project Objectives

- Develop an automated security alert processing pipeline.
- Process structured Wazuh JSON security alerts.
- Extract relevant security event attributes.
- Identify affected accounts and source systems.
- Integrate internal asset inventory information.
- Incorporate MITRE ATT&CK classifications.
- Integrate AbuseIPDB threat intelligence.
- Calculate contextual security risk scores.
- Generate investigation recommendations.
- Assign security incident priorities.
- Store enriched security records in JSONL format.
- Support automated incident registration.
- Troubleshoot Python implementation errors.
- Validate integrated security automation functionality.
- Reduce repetitive manual SOC alert triage.

## Technologies Utilized

| Technology | Purpose |
|---|---|
| Python 3 | Security automation and event processing |
| Wazuh SIEM | Security alert generation |
| MITRE ATT&CK | Adversary behavior classification |
| AbuseIPDB | External IP reputation intelligence |
| JSON | Structured security alert representation |
| JSONL | Enriched security event storage |
| CSV | Incident register storage |
| REST API | Threat intelligence integration |
| Linux | Automation hosting environment |
| Bash | Script execution and administration |
| jq | Structured security data analysis |
| Active Directory | Identity security telemetry |
| Kerberos | Authentication activity |
| VMware ESXi | Virtualized security infrastructure |
| GitHub | Technical documentation and version control |

## Development Environment

| Component | Configuration |
|---|---|
| Automation Host | WAZUH01 |
| Operating System | Linux |
| Programming Language | Python 3 |
| Primary Script | soc_enrichment.py |
| SIEM Platform | Wazuh |
| Threat Framework | MITRE ATT&CK |
| Intelligence Provider | AbuseIPDB |
| Input Format | JSON |
| Output Format | JSONL |
| Environment | SOC-HOMELAB |
| Primary Detection | Rule 100101 |

## Security Alert Enrichment Concepts

Raw SIEM security alerts provide information
about detected activity.

However, additional context is frequently
required before an analyst can determine
the appropriate investigation priority.

Security alert enrichment supplements
the original detection with information
such as:

- Asset identity.
- Asset criticality.
- Affected user account.
- Threat behavior classification.
- Detection confidence.
- External reputation intelligence.
- Contextual risk assessment.
- Investigation recommendations.
- Incident priority.

The enrichment process supports more
consistent and informed SOC investigations.

## Security Automation Architecture

```mermaid
flowchart TD
    A["Windows 11 Workstation"] --> B["Active Directory Authentication"]
    B --> C["DC01 Security Events"]
    C --> D["Wazuh Agent"]
    D --> E["Wazuh Manager"]
    E --> F["Custom Detection Rule 100101"]
    F --> G["Raw JSON Security Alert"]
    G --> H["soc_enrichment.py"]
    H --> I["Security Field Extraction"]
    I --> J["Internal Asset Identification"]
    I --> K["MITRE ATT&CK Classification"]
    I --> L["AbuseIPDB Reputation"]
    J --> M["Risk Scoring Engine"]
    K --> M
    L --> M
    M --> N["Investigation Recommendations"]
    M --> O["Incident Priority"]
    N --> P["Enriched JSONL Record"]
    O --> P
    P --> Q["Incident Tracker"]
    Q --> R["Incident Register"]
    R --> S["SOC Analyst Investigation"]
```

This diagram represents the functional
architecture of the laboratory automation
pipeline rather than an exact runtime
execution trace.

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
        └── incident_register.csv
```

The directory structure represents relevant
components of the implemented security
automation framework.

Additional supporting modules and files
may exist within the original environment.

## Primary Alert Enrichment Module

### Script Name

```text
soc_enrichment.py
```

### Script Location

```text
~/soc-automation/threat-intelligence/scripts/
```

### Functional Responsibilities

- Receive structured Wazuh security alert data.
- Extract detection rule information.
- Extract monitored endpoint information.
- Extract Windows security event attributes.
- Identify the originating source IP address.
- Identify the affected user account.
- Retrieve internal asset information.
- Retrieve MITRE ATT&CK context.
- Retrieve available IP reputation intelligence.
- Calculate contextual security risk.
- Incorporate investigation recommendations.
- Generate an enriched security record.
- Write enriched records to JSONL storage.
- Support downstream incident registration.

## Security Automation Module Integration

| Module | Responsibility |
|---|---|
| soc_enrichment.py | Coordinates security alert enrichment |
| mitre_enrichment.py | Provides threat behavior classification |
| risk_scoring.py | Calculates contextual security risk |
| investigation_recommendations.py | Provides investigation guidance |
| incident_tracker.py | Maintains incident tracking records |
| AbuseIPDB integration | Retrieves IP reputation context |
| Asset enrichment function | Identifies internal system context |

The modular architecture separates
individual security automation functions
to support maintainability and future
development.

## Wazuh Security Alert Input

Wazuh generates structured JSON security
alerts containing detection and event
information.

### Wazuh Alert File

```text
/var/ossec/logs/alerts/alerts.json
```

Relevant security information can be
extracted from nested JSON fields.

## Security Event Field Extraction

| Wazuh Field | Investigation Purpose |
|---|---|
| timestamp | Event chronology |
| rule.id | Detection rule identification |
| rule.level | Native detection severity |
| rule.description | Detection description |
| agent.id | Monitored agent identifier |
| agent.name | Monitored endpoint identity |
| data.win.system.eventID | Windows security event identifier |
| data.win.eventdata.ipAddress | Authentication source IP |
| data.win.eventdata.targetUserName | Affected user account |

Field availability depends on the
underlying event, decoder, and
Wazuh configuration.

Not every security alert contains
all listed attributes.

The monitored Wazuh agent and the
originating source workstation may
represent different systems.

For domain authentication events,
the monitored agent may be the
domain controller while the source
address identifies a workstation.

## Representative Raw Security Alert

The following example illustrates
the structure of an authentication
security alert.

```json
{
  "rule": {
    "id": "100101",
    "level": 10,
    "description": "Repeated authentication failures"
  },
  "agent": {
    "name": "DC01"
  },
  "data": {
    "win": {
      "system": {
        "eventID": "4771"
      },
      "eventdata": {
        "ipAddress": "REDACTED",
        "targetUserName": "siemtest"
      }
    }
  }
}
```

This example is a reconstructed
illustration, not an original exported
Wazuh alert.

Event ID 4771 is included as a relevant
Kerberos authentication event example.

The exact original event record requires
verification against retained evidence.

## Representative Python Field Extraction

The following example illustrates
a defensive approach to extracting
nested security event attributes.

```python
def extract_alert_fields(alert):
    rule = alert.get("rule") or {}
    agent = alert.get("agent") or {}

    data = alert.get("data") or {}
    win = data.get("win") or {}

    eventdata = win.get("eventdata") or {}
    system = win.get("system") or {}

    return {
        "timestamp": alert.get("timestamp"),
        "rule_id": rule.get("id"),
        "rule_level": rule.get("level"),
        "description": rule.get("description"),
        "agent_name": agent.get("name"),
        "event_id": system.get("eventID"),
        "source_ip": eventdata.get("ipAddress"),
        "target_account": eventdata.get("targetUserName")
    }
```

This implementation is a reconstructed
example rather than a verbatim copy
of the original laboratory script.

Additional type validation would be
required for production-grade processing.

## Internal Asset Enrichment

Internal asset enrichment associates
security events with known systems
within the laboratory environment.

### Observed Asset Context

| Attribute | Observed Value |
|---|---|
| Asset Name | WIN11-01 |
| Operating System | Windows 11 |
| Asset Role | Domain-Joined Workstation |
| Asset Criticality | MEDIUM |
| Environment | SOC-HOMELAB |

Asset enrichment provides additional
organizational context for security
risk assessment.

Internal network addresses have been
excluded from public documentation.

## MITRE ATT&CK Enrichment

The pipeline incorporates threat
behavior classifications from the
MITRE ATT&CK enrichment module.

### Observed Threat Classification

| Attribute | Value |
|---|---|
| Wazuh Rule ID | 100101 |
| MITRE Technique | T1110 |
| Technique Name | Brute Force |
| Tactic ID | TA0006 |
| Tactic Name | Credential Access |
| Detection Confidence | MEDIUM |

The classification identifies behavior
associated with the detection.

It does not independently establish
malicious intent or successful compromise.

## Threat Intelligence Enrichment

The pipeline incorporates available
IP reputation information through
the AbuseIPDB integration.

Relevant intelligence may include:

- IP abuse confidence score.
- Reported abuse activity.
- Infrastructure context.
- Historical abuse reports.
- Reputation lookup availability.

Public IP reputation information should
supplement internal security telemetry.

Private network addresses should be
investigated primarily using internal
asset and authentication information.

## Automated Risk-Scoring Integration

The enrichment pipeline incorporates
the custom risk-scoring engine
developed during Phase 11.

Relevant scoring components include:

| Component | Purpose |
|---|---|
| Rule Severity | Native SIEM detection importance |
| Asset Criticality | Importance of the identified asset |
| Detection Confidence | Confidence in threat classification |
| IP Reputation | Additional external threat context |

### Observed Risk Assessment

| Attribute | Value |
|---|---|
| Rule ID | 100101 |
| Rule Severity | 10 |
| Asset Criticality | MEDIUM |
| Detection Confidence | MEDIUM |
| Risk Score | 60 |
| Risk Classification | HIGH |
| Incident Priority | P2 |

The scoring values represent the
custom DotsonLab risk methodology.

They are not official Wazuh or
MITRE ATT&CK severity classifications.

## Automated Investigation Recommendations

The security automation framework
generates investigation guidance
associated with the detected behavior.

Observed recommendations included:

1. Identify the originating workstation.
2. Review authentication failures.
3. Identify the affected user account.
4. Investigate Windows Event ID 4740.
5. Determine whether successful authentication
   followed repeated failures.
6. Determine whether the activity was authorized.
7. Investigate activity associated with the
   identified source IP address.
8. Escalate suspicious activity when warranted.

Automated recommendations support
analyst investigations but do not
replace human judgment.

## Alert Enrichment Processing Workflow

```mermaid
flowchart TD
    A["Receive Wazuh Alert"] --> B["Parse JSON"]
    B --> C{"Valid Security Record?"}
    C -->|No| D["Record Processing Error"]
    C -->|Yes| E["Extract Security Fields"]
    E --> F["Identify Source Asset"]
    E --> G["Retrieve MITRE Classification"]
    E --> H["Retrieve Reputation Context"]
    F --> I["Calculate Contextual Risk"]
    G --> I
    H --> I
    I --> J["Assign Risk Classification"]
    J --> K["Assign Incident Priority"]
    K --> L["Generate Investigation Guidance"]
    L --> M["Build Enriched Security Record"]
    M --> N["Write JSONL Output"]
    N --> O["Downstream Incident Tracking"]
```

The workflow includes recommended
validation and error-handling controls
that have not all been independently
verified in the original implementation.

## JSONL Security Record Storage

The enrichment framework stores
processed security records using
JSON Lines format.

### Output File

```text
~/soc-automation/threat-intelligence/logs/enriched_alerts.jsonl
```

JSONL stores one JSON object per line.

This format supports:

- Sequential event processing.
- Structured security data storage.
- Incremental record writing.
- Command-line security analysis.
- Automated downstream processing.
- Historical alert investigation.
- Integration with incident tracking.
- Potential future SIEM ingestion.

## Representative JSONL Writing Function

```python
import json
from pathlib import Path


def write_enriched_alert(record, output_path):
    path = Path(output_path)

    path.parent.mkdir(
        parents=True,
        exist_ok=True
    )

    with path.open("a", encoding="utf-8") as output:
        output.write(
            json.dumps(record) + "\n"
        )
```

This example illustrates a basic
JSONL output mechanism.

It is not a verified copy of the
original laboratory implementation.

Production implementations should
also consider file permissions,
concurrent writers, log rotation,
storage limits, and write failures.

## Representative Enriched Security Record

The following record reconstructs
observed laboratory enrichment values.

```json
{
  "rule_id": "100101",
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

The field organization has been
simplified for public documentation.

The record is not an unmodified
export from the original environment.

## Raw Alert Versus Enriched Alert

| Security Attribute | Raw Alert | Enriched Record |
|---|---|---|
| Rule ID | Available | Retained |
| Detection Severity | Available | Used for risk assessment |
| Agent Identity | Available | Used for investigation |
| Source IP | Event dependent | Used for enrichment |
| Target Account | Event dependent | Used for investigation |
| Asset Criticality | Additional context required | Enriched |
| MITRE Classification | Rule dependent | Custom mapping applied |
| Detection Confidence | Additional context required | Enriched |
| IP Reputation | Additional context required | Lookup supported |
| Contextual Risk Score | Custom calculation required | Calculated |
| Incident Priority | Custom calculation required | Assigned |
| Investigation Guidance | Additional context required | Generated |

The comparison illustrates the
additional contextual capabilities
provided by the custom pipeline.

## Python Development and Troubleshooting

During development, the primary
enrichment script encountered a
Python syntax error.

### Observed Issue

```text
SyntaxError
```

The error was associated with
mismatched parentheses in the
Python implementation.

### Troubleshooting Methodology

- Identify the reported syntax error.
- Review the affected Python expression.
- Inspect opening and closing parentheses.
- Review nested function calls.
- Correct the syntax structure.
- Revalidate the Python script.
- Resume enrichment testing.
- Inspect generated security records.

### Python Syntax Validation

```bash
python3 -m py_compile soc_enrichment.py
```

### Validation Outcome

The syntax error was corrected.

Subsequent Python compilation
completed without reported errors.

The enrichment workflow was
successfully resumed.

Successful syntax compilation
does not independently establish
that all runtime logic is correct.

Additional functional testing
was performed through subsequent
enrichment and incident tracking.

## Security Alert Monitoring

### Monitor Domain Controller Alerts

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

This command was used during
laboratory troubleshooting to
monitor newly generated alerts
associated with DC01.

### Monitor Custom Authentication Alerts

```bash
sudo tail -n 0 -F /var/ossec/logs/alerts/alerts.json |
jq --unbuffered -c '
select((.rule.id | tostring) == "100101") |
{
    timestamp,
    rule_id: .rule.id,
    agent: .agent.name,
    source_ip: .data.win.eventdata.ipAddress,
    target_account: .data.win.eventdata.targetUserName
}'
```

This command provides a representative
procedure for monitoring custom
authentication detections.

## Enriched Alert Validation

### Navigate to the Automation Project

```bash
cd ~/soc-automation/threat-intelligence
```

### Review Recent Enriched Records

```bash
tail -n 5 logs/enriched_alerts.jsonl | jq .
```

### Extract Risk Assessment Fields

```bash
tail -n 5 logs/enriched_alerts.jsonl |
jq '{
    rule_id,
    source_ip,
    target_account,
    risk_score,
    risk_level,
    incident_priority
}'
```

### Search for HIGH-Risk Alerts

```bash
jq -c '
select(.risk_level == "HIGH")
' logs/enriched_alerts.jsonl
```

### Search for CRITICAL-Risk Alerts

```bash
jq -c '
select(.risk_level == "CRITICAL")
' logs/enriched_alerts.jsonl
```

### Search for P2 Incidents

```bash
jq -c '
select(.incident_priority == "P2")
' logs/enriched_alerts.jsonl
```

These commands provide representative
analysis and validation procedures.

Exact field names should be confirmed
against the original output schema.

## End-to-End Laboratory Validation

The security automation framework
was evaluated using authorized
authentication security testing.

### Test Scenario

Repeated invalid authentication
attempts were generated within the
Active Directory laboratory.

Custom Wazuh detection rule 100101
was used to identify authentication
failure behavior.

The security automation framework
subsequently processed relevant
alert data and generated enriched
security records.

### Observed Validation Results

| Validation Component | Result |
|---|---|
| Custom Wazuh Detection | Validated |
| Rule ID Extraction | 100101 |
| Target Account Extraction | siemtest |
| Asset Identification | WIN11-01 |
| MITRE ATT&CK Classification | T1110 |
| Detection Confidence | MEDIUM |
| Asset Criticality | MEDIUM |
| Contextual Risk Score | 60 |
| Risk Classification | HIGH |
| Incident Priority | P2 |
| Enriched JSONL Record | Generated |
| Python Syntax Validation | Passed |
| Incident Registration | Validated |

The test activity was authorized
and does not establish an actual
unauthorized security compromise.

## Downstream Incident Management Integration

Enriched security records support
the automated incident tracking
framework.

```mermaid
flowchart LR
    A["Raw Wazuh Alert"] --> B["Python Enrichment"]
    B --> C["Asset and Threat Context"]
    C --> D["Risk Assessment"]
    D --> E["Enriched JSONL Record"]
    E --> F["Incident Tracker"]
    F --> G["Incident JSON Record"]
    F --> H["CSV Incident Register"]
    G --> I["SOC Investigation"]
    H --> I
```

### Observed Incident Record

| Attribute | Value |
|---|---|
| Incident ID | INC-20261123-8CF32ED1 |
| Detection Rule | 100101 |
| Target Account | siemtest |
| Risk Score | 60 |
| Risk Level | HIGH |
| Incident Priority | P2 |
| Incident Status | OPEN |

The incident record demonstrates
successful integration between
security enrichment and incident
management.

The OPEN status represents the
observed register state during
laboratory validation.

## Security Automation Benefits

### Reduced Manual Alert Enrichment

Automated processing provides
a repeatable mechanism for
adding investigative context.

### Consistent Threat Classification

MITRE ATT&CK mappings provide
standardized behavioral context.

### Risk-Based Investigation

Contextual scoring supports
prioritization beyond native
SIEM severity.

### Improved Analyst Guidance

Automated recommendations provide
structured investigation procedures.

### Structured Security Records

JSONL output supports subsequent
analysis and automated processing.

### Incident Management Integration

Enriched records support downstream
incident registration and tracking.

These benefits describe the intended
operational capabilities.

Formal measurements of analyst time
savings and processing performance
have not yet been established.

## SOAR Capability Assessment

Security Orchestration, Automation,
and Response platforms combine
security tools, automated workflows,
and incident response capabilities.

The DotsonLab project demonstrates
several foundational SOAR-style
capabilities.

| SOAR Capability | Project Status |
|---|---|
| Security Alert Processing | Implemented |
| Automated Alert Enrichment | Validated |
| Threat Intelligence Integration | Implemented |
| MITRE ATT&CK Classification | Validated |
| Asset Context Integration | Validated |
| Automated Risk Scoring | Validated |
| Incident Prioritization | Validated |
| Investigation Recommendations | Validated |
| Incident Registration | Validated |
| Automated Containment | Not Implemented |
| Analyst Approval Workflows | Planned |
| Automated Response Playbooks | Planned |
| Enterprise Case Management | Planned |
| Continuous Processing Service | Requires Verification |

The project represents a foundational
SOAR-style automation framework rather
than a complete enterprise SOAR platform.

## Recommended Pipeline Error Handling

| Error Condition | Recommended Handling |
|---|---|
| Invalid JSON | Record error and isolate malformed input |
| Missing Rule ID | Flag record for investigation |
| Missing Source IP | Continue with available context |
| Unknown Asset | Apply documented unknown-asset logic |
| Unknown MITRE Mapping | Mark detection as unmapped |
| API Authentication Error | Record intelligence lookup failure |
| API Rate Limit | Apply controlled retry procedures |
| Missing Reputation Data | Mark intelligence unavailable |
| File Write Failure | Record error and preserve input |
| Duplicate Security Alert | Apply deduplication controls |
| Unexpected Python Exception | Log error and investigate |

These controls represent recommended
pipeline improvements.

Not every error-handling condition
has been independently validated
within the laboratory implementation.

## Security and Privacy Considerations

- Protect threat intelligence API keys.
- Restrict access to security event records.
- Sanitize public documentation.
- Avoid publishing internal IP addresses.
- Avoid publishing authentication credentials.
- Validate security alert input.
- Protect enriched security records.
- Preserve original event evidence.
- Maintain appropriate file permissions.
- Distinguish missing intelligence from
  a reputation score of zero.
- Avoid automated malicious attribution.
- Require analyst review before containment.

## Pipeline Reliability Considerations

Future production-oriented development
should evaluate:

- Alert processing throughput.
- Duplicate event detection.
- Processing checkpoints.
- Service restart behavior.
- Error recovery.
- API request timeouts.
- Intelligence caching.
- Log rotation.
- Storage capacity.
- File integrity verification.
- Concurrent event processing.
- Automated health monitoring.

These considerations establish
a roadmap for improving the
reliability of the automation
framework.

## Technical Accomplishments

- Developed a Python-based SOC alert
  enrichment pipeline.
- Integrated structured Wazuh security
  alert processing.
- Extracted authentication security
  event attributes.
- Integrated internal asset identification.
- Incorporated MITRE ATT&CK threat
  behavior classifications.
- Integrated AbuseIPDB reputation
  intelligence.
- Incorporated contextual security
  risk calculations.
- Generated automated investigation
  recommendations.
- Validated HIGH-risk security
  classification.
- Validated automated P2 incident
  prioritization.
- Implemented JSONL enriched
  security record storage.
- Corrected Python syntax errors.
- Validated Python script compilation.
- Integrated enriched security records
  with incident tracking.
- Established foundational SOAR-style
  automation capabilities.

## Skills Demonstrated

- Python programming
- Security automation
- SOC engineering
- SIEM alert processing
- JSON and JSONL data processing
- Detection engineering
- Cyber threat hunting
- Cyber Threat Intelligence
- REST API integration
- MITRE ATT&CK classification
- Asset enrichment
- Contextual risk scoring
- Incident prioritization
- Linux administration
- Python debugging
- Modular software development
- Security workflow design
- Incident management integration
- Technical documentation

## Supporting Evidence

Original source code, screenshots,
and sanitized security records will
be added when available.

Planned evidence includes:

- Original soc_enrichment.py source code.
- Python syntax error troubleshooting.
- Successful Python compilation.
- Wazuh JSON alert records.
- Security event field extraction.
- Internal asset enrichment output.
- MITRE ATT&CK classification output.
- AbuseIPDB enrichment results.
- Contextual risk assessment output.
- Enriched JSONL security records.
- P2 incident prioritization.
- Incident JSON records.
- Incident register CSV output.
- Automated security workflow validation.

## Project Limitations

- Original source code requires review
  before public release.
- Current validated scenario focuses
  on authentication security detections.
- Continuous unattended processing
  has not been independently verified.
- Enterprise-scale throughput testing
  remains planned.
- Comprehensive exception handling
  requires additional validation.
- Automated alert deduplication
  requires verification.
- Dynamic asset addressing may affect
  enrichment accuracy.
- Automated containment is not implemented.
- Formal analyst time savings have
  not been measured.
- Production-grade case management
  remains a future objective.

## Project Outcome

Successfully developed and validated
an integrated Python-based security
alert enrichment framework within
the DotsonLab enterprise SOC environment.

The framework demonstrated the ability
to transform raw security alert data
into structured investigative records
containing threat classifications,
asset context, contextual risk
assessments, and incident priorities.

Successful testing demonstrated
a HIGH-risk classification with
a risk score of 60 and automated
P2 incident prioritization.

The enriched security records were
subsequently incorporated into the
automated incident tracking framework.

This project establishes a foundation
for advanced SOC automation, security
orchestration, detection engineering,
and intelligence-driven threat hunting.

## Future Development

- Continuous Wazuh alert processing.
- Dedicated systemd automation service.
- Automated processing checkpoints.
- Alert deduplication.
- Multi-threaded event processing.
- Asynchronous API requests.
- Threat intelligence caching.
- Automated retry mechanisms.
- Structured application logging.
- Pipeline health monitoring.
- Automated regression testing.
- Docker-based deployment.
- OpenSearch integration.
- Microsoft Sentinel integration.
- TheHive case management integration.
- Shuffle SOAR integration.
- Analyst approval workflows.
- Automated incident response playbooks.
- Security metrics and dashboards.
- Automated evidence preservation.

## References

- Wazuh Documentation:
  https://documentation.wazuh.com/

- MITRE ATT&CK:
  https://attack.mitre.org/

- AbuseIPDB API Documentation:
  https://docs.abuseipdb.com/

- Python Documentation:
  https://docs.python.org/3/

- JSON Lines:
  https://jsonlines.org/

## Next Phase

Automated Security Incident Tracking
and Incident Management Framework.

---

Author: De'Angelo Dotson

Project: DotsonLab Enterprise SOC/SIEM Home Lab

Environment: Independent Cybersecurity Laboratory

Classification: SOC Engineering and Security Automation
