# Phase 11 — Python-Based Automated Risk Scoring and Incident Prioritization

![Status](https://img.shields.io/badge/Status-Completed-success)
![Language](https://img.shields.io/badge/Language-Python-blue)
![Category](https://img.shields.io/badge/Category-SOC%20Automation-red)
![SIEM](https://img.shields.io/badge/SIEM-Wazuh-orange)
![Framework](https://img.shields.io/badge/Framework-MITRE%20ATT%26CK-red)
![Intelligence](https://img.shields.io/badge/Intelligence-AbuseIPDB-purple)
![Risk](https://img.shields.io/badge/Security-Risk%20Assessment-green)

## Executive Summary

Developed and validated a custom Python-based
security risk-scoring engine within the DotsonLab
enterprise SOC environment.

The risk-scoring engine extends native Wazuh
security alert severity by incorporating asset
criticality, detection confidence, MITRE ATT&CK
context, and external IP reputation intelligence.

The framework transforms raw security detections
into contextual risk assessments that support
automated security alert triage and incident
prioritization.

Controlled laboratory testing successfully
demonstrated HIGH and CRITICAL risk classifications,
including automated P2 incident prioritization.

This project establishes a foundation for
risk-based SOC operations, security automation,
and intelligence-driven threat hunting.

## Project Objectives

- Develop a custom Python risk-scoring engine.
- Incorporate native Wazuh detection severity.
- Integrate internal asset criticality.
- Incorporate detection confidence.
- Integrate MITRE ATT&CK threat classification.
- Incorporate external IP reputation intelligence.
- Calculate numerical security risk scores.
- Assign contextual risk classifications.
- Automate security incident prioritization.
- Generate actionable investigation recommendations.
- Validate scoring logic using controlled test cases.
- Reduce repetitive manual security alert triage.
- Support automated incident registration.

## Technologies Utilized

| Technology | Purpose |
|---|---|
| Python 3 | Risk calculation and automation |
| Wazuh SIEM | Security detection and alert generation |
| MITRE ATT&CK | Threat behavior classification |
| AbuseIPDB | IP reputation intelligence |
| JSON | Structured security data |
| JSONL | Enriched alert storage |
| CSV | Incident register storage |
| Linux | Automation hosting environment |
| Bash | Script execution and validation |
| jq | Structured alert analysis |
| Active Directory | Authentication telemetry |
| VMware ESXi | Virtualized security infrastructure |
| GitHub | Technical documentation and version control |

## Development Environment

| Component | Configuration |
|---|---|
| Automation Host | WAZUH01 |
| Programming Language | Python 3 |
| Operating System | Linux |
| Primary Script | risk_scoring.py |
| SIEM Platform | Wazuh |
| Threat Framework | MITRE ATT&CK |
| Intelligence Provider | AbuseIPDB |
| Environment | SOC-HOMELAB |
| Primary Detection | Rule 100101 |

## Risk-Based Security Operations

Traditional SIEM alert severity provides an
initial indication of the importance of a
security detection.

However, identical security events may present
different levels of organizational risk depending
on the affected asset, detection confidence,
and surrounding threat intelligence.

For example, suspicious authentication activity
involving a critical domain controller may
require different prioritization than similar
activity involving a standard workstation.

Contextual risk scoring allows security teams
to incorporate additional investigative factors
when evaluating security alerts.

## Risk-Scoring Architecture

```mermaid
flowchart TD
    A["Windows Security Telemetry"] --> B["Wazuh SIEM"]
    B --> C["Custom Detection Rule 100101"]
    C --> D["Raw Security Alert"]
    D --> E["Python Risk Scoring Engine"]
    D --> F["Wazuh Rule Severity"]
    D --> G["Asset Identification"]
    D --> H["MITRE ATT&CK Enrichment"]
    D --> I["AbuseIPDB Intelligence"]
    G --> J["Asset Criticality"]
    H --> K["Detection Confidence"]
    F --> E
    J --> E
    K --> E
    I --> E
    E --> L["Numerical Risk Score"]
    L --> M["Risk Classification"]
    M --> N["Incident Priority"]
    N --> O["Investigation Recommendations"]
    N --> P["Incident Registration"]
    O --> Q["SOC Analyst Investigation"]
    P --> Q
```

## Security Automation Project Structure

```text
soc-automation/
└── threat-intelligence/
    ├── scripts/
    │   ├── risk_scoring.py
    │   ├── mitre_enrichment.py
    │   ├── investigation_recommendations.py
    │   ├── soc_enrichment.py
    │   └── incident_tracker.py
    ├── logs/
    │   └── enriched_alerts.jsonl
    └── incidents/
        └── incident_register.csv
```

The directory structure illustrates relevant
components of the laboratory automation project.

## Risk-Scoring Engine

### Primary Script

```text
risk_scoring.py
```

### Functional Responsibilities

- Accept a security detection rule identifier.
- Accept the native Wazuh rule severity.
- Accept the originating source IP address.
- Identify the associated internal asset.
- Retrieve asset criticality information.
- Retrieve MITRE ATT&CK classification.
- Retrieve detection confidence information.
- Calculate a contextual risk score.
- Apply reputation-based risk adjustments.
- Assign a security risk classification.
- Support downstream incident prioritization.

## Risk Calculation Components

| Component | Purpose |
|---|---|
| Wazuh Rule Severity | Initial detection importance |
| Asset Criticality | Importance of the identified system |
| Detection Confidence | Confidence in detection classification |
| IP Reputation | Additional external threat context |
| MITRE ATT&CK | Associated adversary behavior |
| Incident Priority | Investigation prioritization |

MITRE ATT&CK provides behavioral context.
The associated detection confidence contributes
to the custom numerical risk calculation.

## Asset Criticality Scoring

The laboratory risk-scoring framework utilizes
defined numerical values for asset criticality.

| Asset Criticality | Risk Points |
|---|---:|
| LOW | 10 |
| MEDIUM | 20 |
| HIGH | 35 |
| UNKNOWN | 15 |

### Python Criticality Configuration

The following values were used within the
laboratory risk-scoring framework.

```python
CRITICALITY_POINTS = {
    "LOW": 10,
    "MEDIUM": 20,
    "HIGH": 35,
    "UNKNOWN": 15
}
```

Asset criticality provides organizational
context beyond the native detection severity.

## Asset Classification Examples

| Asset Type | Illustrative Criticality |
|---|---|
| Domain Controller | HIGH |
| Critical Infrastructure Server | HIGH |
| Security Monitoring Server | HIGH |
| Domain-Joined Workstation | MEDIUM |
| Standard Laboratory Endpoint | LOW |
| Unidentified Asset | UNKNOWN |

These classifications illustrate potential
asset inventory assignments.

Not every listed asset classification has
been independently verified against the
original laboratory inventory.

## Detection Confidence Scoring

Detection confidence provides additional
context concerning the security detection.

| Detection Confidence | Risk Points |
|---|---:|
| LOW | 5 |
| MEDIUM | 15 |
| HIGH | 25 |
| UNKNOWN | 0 |

### Python Confidence Configuration

```python
CONFIDENCE_POINTS = {
    "LOW": 5,
    "MEDIUM": 15,
    "HIGH": 25,
    "UNKNOWN": 0
}
```

These values represent the custom DotsonLab
risk-scoring methodology.

They are not official MITRE ATT&CK or
Wazuh risk-scoring standards.

## Risk Calculation Methodology

The conceptual risk-scoring model combines
multiple contextual security factors.

```text
Base Risk Score
    =
Detection Severity Contribution
    +
Asset Criticality Points
    +
Detection Confidence Points
```

External reputation information may provide
an additional risk adjustment.

```text
Final Risk Score
    =
Base Risk Score
    +
IP Reputation Adjustment
```

The exact native severity weighting formula
and complete classification thresholds
require verification against the original
Python source code.

## Python Function Architecture

### calculate_risk()

The primary risk calculation function accepts
the following security attributes:

```python
calculate_risk(rule_id, rule_level, source_ip)
```

The function retrieves additional context
using supporting enrichment functions.

```text
calculate_risk()
    |
    +-- enrich_ip()
    |       |
    |       +-- Asset identification
    |       +-- Asset role
    |       +-- Asset criticality
    |
    +-- enrich_rule()
    |       |
    |       +-- MITRE technique
    |       +-- MITRE tactic
    |       +-- Detection confidence
    |
    +-- Contextual risk calculation
    |
    +-- Risk classification
```

This modular approach separates asset
identification, threat classification,
and security risk calculation.

## Observed Asset Enrichment

The following asset information was
returned during laboratory testing.

| Attribute | Observed Value |
|---|---|
| Asset Name | WIN11-01 |
| Operating System | Windows 11 |
| Asset Role | Domain-Joined Workstation |
| Asset Criticality | MEDIUM |
| Criticality Points | 20 |
| Environment | SOC-HOMELAB |

Internal network addressing has been
excluded from public documentation.

## Observed MITRE ATT&CK Enrichment

| Attribute | Observed Value |
|---|---|
| Wazuh Rule ID | 100101 |
| Rule Severity | 10 |
| Technique ID | T1110 |
| Technique Name | Brute Force |
| Tactic | Credential Access |
| Detection Confidence | MEDIUM |
| Confidence Points | 15 |

The authentication detection was associated
with repeated Kerberos authentication
failures during authorized laboratory testing.

## Risk Calculation Workflow

```mermaid
flowchart TD
    A["Receive Security Alert"] --> B["Extract Rule ID"]
    A --> C["Extract Rule Severity"]
    A --> D["Extract Source IP"]
    D --> E["Identify Internal Asset"]
    E --> F["Retrieve Criticality Points"]
    B --> G["Retrieve MITRE Mapping"]
    G --> H["Retrieve Confidence Points"]
    C --> I["Calculate Base Risk"]
    F --> I
    H --> I
    D --> J["Evaluate Reputation Intelligence"]
    I --> K["Apply Reputation Adjustment"]
    J --> K
    K --> L["Calculate Final Risk Score"]
    L --> M["Assign Risk Classification"]
    M --> N["Assign Incident Priority"]
    N --> O["Generate Enriched Security Record"]
```

## Risk Classification Model

The risk-scoring framework supports
contextual security risk classifications.

| Classification | General Interpretation |
|---|---|
| LOW | Limited immediate security concern |
| MEDIUM | Additional investigation warranted |
| HIGH | Prioritized security investigation |
| CRITICAL | Urgent analyst review warranted |

These descriptions represent intended
operational interpretations.

HIGH and CRITICAL classifications were
successfully demonstrated during testing.

The complete numerical classification
thresholds require original source-code
verification.

## Incident Prioritization Model

| Priority | Suggested Operational Meaning |
|---|---|
| P1 | Critical incident requiring immediate attention |
| P2 | High-priority security investigation |
| P3 | Standard security investigation |
| P4 | Lower-priority monitoring or review |

This table describes a proposed operational
priority model.

P2 incident prioritization was successfully
observed in the laboratory.

Other priority assignments require further
validation against the implemented logic.

## Laboratory Risk-Scoring Validation

### Test 01 — Custom Authentication Detection

The following command format was used
to execute the risk-scoring engine.

```bash
python3 risk_scoring.py 100101 10 <SOURCE_IP>
```

The source IP placeholder represents the
authorized laboratory workstation address.

### Observed Input Values

| Input | Value |
|---|---|
| Rule ID | 100101 |
| Rule Severity | 10 |
| Source Asset | WIN11-01 |
| Asset Criticality | MEDIUM |
| Detection Confidence | MEDIUM |
| MITRE Technique | T1110 |

### Observed Results

| Output | Value |
|---|---|
| Risk Score | 60 |
| Risk Classification | HIGH |
| Incident Priority | P2 |

The result demonstrates successful contextual
risk assessment of a custom authentication
security detection.

## IP Reputation Risk Adjustment

The security automation framework includes
a reputation risk calculation function.

```text
calculate_reputation_risk()
```

This capability evaluates whether external
IP reputation intelligence should influence
the existing security risk score.

The function was evaluated using controlled
reputation test values.

## Test 02 — Baseline Reputation Assessment

| Attribute | Value |
|---|---:|
| Base Risk Score | 60 |
| Abuse Confidence Score | 0 |
| Reputation Adjustment | 0 |
| Final Risk Score | 60 |

### Result

```text
Risk Classification: HIGH
```

A reputation score of zero did not increase
the baseline risk assessment.

The original detection remained worthy
of prioritized investigation.

## Test 03 — Elevated Reputation Assessment

| Attribute | Value |
|---|---:|
| Base Risk Score | 60 |
| Abuse Confidence Score | 85 |
| Reputation Adjustment | 25 |
| Final Risk Score | 85 |

### Result

```text
Risk Classification: CRITICAL
```

The elevated reputation test value increased
the contextual risk assessment from HIGH
to CRITICAL.

The reputation score was a controlled test
input and does not establish that an actual
external IP address was confirmed malicious.

## Risk-Scoring Test Comparison

| Test Scenario | Base Score | Reputation Score | Adjustment | Final Score | Classification |
|---|---:|---:|---:|---:|---|
| Baseline Reputation | 60 | 0 | 0 | 60 | HIGH |
| Elevated Reputation | 60 | 85 | 25 | 85 | CRITICAL |

## Risk Escalation Visualization

```mermaid
flowchart TD
    A["Custom Detection Rule 100101"] --> B["Base Risk Score: 60"]
    B --> C["Reputation Score: 0"]
    B --> D["Reputation Score: 85"]
    C --> E["Risk Adjustment: +0"]
    D --> F["Risk Adjustment: +25"]
    E --> G["Final Risk Score: 60"]
    F --> H["Final Risk Score: 85"]
    G --> I["HIGH Risk"]
    H --> J["CRITICAL Risk"]
    I --> K["Prioritized Investigation"]
    J --> L["Urgent Analyst Review"]
```

The controlled reputation test increased
the risk score by 25 points.

This represents an approximately 41.7 percent
increase relative to the original score of 60.

The percentage describes the numerical
change in the custom score, not a measured
increase in the probability of compromise.

## Representative Python Test Implementation

The following example demonstrates how
the observed reputation test cases could
be represented as repeatable regression tests.

This is a proposed testing implementation,
not the original laboratory test script.

```python
def test_observed_reputation_cases():
    cases = [
        {
            "base_score": 60,
            "abuse_confidence_score": 0,
            "expected_score": 60,
            "expected_level": "HIGH"
        },
        {
            "base_score": 60,
            "abuse_confidence_score": 85,
            "expected_score": 85,
            "expected_level": "CRITICAL"
        }
    ]

    return cases
```

These test fixtures can support future
automated regression testing after
confirming the original function signature
and returned data structure.

## Representative Enriched Security Record

The following JSON reconstructs the observed
laboratory detection and risk-scoring values.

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

The record is a sanitized reconstruction
rather than an unmodified exported alert.

## Integration with Investigation Recommendations

The risk-scoring framework supports
automated analyst investigation guidance.

For the custom authentication detection,
recommended investigation activities included:

1. Identify the originating workstation.
2. Review repeated authentication failures.
3. Identify the affected user account.
4. Investigate Windows Event ID 4740.
5. Review successful authentication activity.
6. Determine whether the activity was authorized.
7. Investigate the identified source system.
8. Escalate suspicious activity when warranted.

Risk-based prioritization helps determine
which security alerts should receive
analyst attention first.

## Integration with Incident Management

```mermaid
flowchart LR
    A["Wazuh Detection"] --> B["MITRE Enrichment"]
    B --> C["Asset Context"]
    C --> D["Threat Intelligence"]
    D --> E["Risk Scoring"]
    E --> F["Risk Classification"]
    F --> G["Incident Priority"]
    G --> H["Incident Record"]
    H --> I["Incident Register"]
    I --> J["SOC Investigation"]
```

The risk-scoring output was incorporated
into the automated incident tracking
capabilities developed during subsequent
laboratory activities.

## Observed Incident Registration

| Attribute | Observed Value |
|---|---|
| Incident ID | INC-20261123-8CF32ED1 |
| Detection Rule | 100101 |
| Target Account | siemtest |
| Risk Score | 60 |
| Risk Level | HIGH |
| Incident Priority | P2 |
| Incident Status | OPEN |

The incident record was generated during
authorized security testing.

The OPEN status reflects the observed
incident register state at the time of
validation rather than a confirmed
unresolved malicious compromise.

## Risk-Scoring Validation Procedures

### Validate Python Syntax

```bash
python3 -m py_compile risk_scoring.py
```

### Execute Risk-Scoring Engine

```bash
python3 risk_scoring.py 100101 10 <SOURCE_IP>
```

### Review Enriched Security Alerts

```bash
tail -n 5 ../logs/enriched_alerts.jsonl | jq .
```

### Extract Risk Classification

```bash
jq -c '{
    rule_id,
    risk_score,
    risk_level,
    incident_priority
}' ../logs/enriched_alerts.jsonl
```

### Review Incident Register

```bash
cat ../incidents/incident_register.csv
```

These commands provide representative
validation and investigation procedures.

Relative file paths assume execution from
the project's scripts directory.

## Validation Results

| Validation Activity | Result |
|---|---|
| Python Risk-Scoring Engine | Implemented |
| Asset Criticality Scoring | Implemented |
| Detection Confidence Scoring | Implemented |
| MITRE ATT&CK Integration | Validated |
| Contextual Risk Score 60 | Validated |
| Reputation Adjustment 0 | Validated |
| Reputation Adjustment 25 | Validated |
| Contextual Risk Score 85 | Validated |
| HIGH Risk Classification | Validated |
| CRITICAL Risk Classification | Validated |
| P2 Incident Prioritization | Validated |
| Investigation Recommendations | Validated |
| Automated Incident Registration | Validated |
| Comprehensive Boundary Testing | Planned |
| Automated Regression Testing | Planned |
| Enterprise Risk Model Calibration | Planned |

## Risk Model Design Considerations

### Asset Criticality

Security alerts involving more important
assets may warrant increased investigative
priority.

### Detection Confidence

Confidence should influence the assessment
without replacing analyst judgment.

### Reputation Intelligence

External reputation information should
supplement internal security evidence.

### Unknown Assets

Unidentified systems require investigation
rather than automatic classification as safe.

### Missing Intelligence

Unavailable reputation information must
be distinguished from a confirmed score
of zero.

### Risk Score Interpretation

A numerical risk score is a prioritization
mechanism, not a direct probability of
malicious activity or compromise.

### Analyst Oversight

High-risk classifications should support
human investigation rather than automatically
establishing malicious intent.

## Risk Model Limitations

- Scoring weights are custom laboratory values.
- Enterprise-scale risk calibration has not
  been performed.
- Complete numerical risk thresholds require
  original source-code verification.
- Comprehensive scoring boundary tests remain
  planned.
- Asset inventory accuracy influences results.
- Detection confidence values require periodic
  evaluation.
- Reputation intelligence may be incomplete.
- Missing intelligence requires explicit handling.
- Dynamic IP addressing may affect asset
  identification.
- Automated containment has not been implemented.
- Risk scores do not independently establish
  malicious activity.
- Formal false-positive and false-negative
  measurements remain planned.

## Recommended Future Test Cases

| Test Scenario | Validation Objective |
|---|---|
| Unknown Rule ID | Validate unmapped detection handling |
| Unknown Source IP | Validate unidentified asset handling |
| Missing Source IP | Validate incomplete alert handling |
| Invalid Rule Severity | Validate input restrictions |
| Missing Reputation Data | Distinguish unavailable intelligence |
| Reputation Score 0 | Validate baseline risk |
| Reputation Score 100 | Validate upper reputation boundary |
| Negative Reputation Score | Reject invalid input |
| Maximum Asset Criticality | Validate high-value asset scoring |
| Unknown Detection Confidence | Validate default scoring behavior |
| Risk Threshold Boundaries | Validate classification transitions |
| Duplicate Alert Processing | Validate incident duplication controls |

These test cases represent proposed
improvements rather than completed tests.

## Technical Accomplishments

- Developed a custom Python security
  risk-scoring engine.
- Implemented asset criticality scoring.
- Implemented detection confidence scoring.
- Integrated Wazuh detection severity.
- Integrated MITRE ATT&CK threat classification.
- Incorporated AbuseIPDB reputation intelligence.
- Validated contextual security risk scoring.
- Demonstrated HIGH risk classification.
- Demonstrated CRITICAL risk classification.
- Validated a 25-point reputation adjustment.
- Demonstrated automated P2 incident prioritization.
- Integrated investigation recommendations.
- Supported automated incident registration.
- Established reusable security automation logic.
- Documented risk model limitations.
- Identified opportunities for automated
  regression testing and risk calibration.

## Skills Demonstrated

- Python programming
- Security automation
- Security risk assessment
- Contextual risk scoring
- SOC alert triage
- Incident prioritization
- Detection engineering
- Cyber threat hunting
- Cyber Threat Intelligence
- MITRE ATT&CK integration
- IP reputation analysis
- Asset criticality assessment
- Detection confidence analysis
- Structured JSON processing
- Modular software development
- Security testing and validation
- Incident management
- Technical documentation

## Supporting Evidence

Original source code, screenshots, and
sanitized validation records will be
added when available.

Planned evidence includes:

- Original risk_scoring.py source code.
- Asset criticality configuration.
- Detection confidence configuration.
- Successful risk calculation output.
- Reputation score zero validation.
- Reputation score 85 validation.
- HIGH risk classification output.
- CRITICAL risk classification output.
- MITRE ATT&CK enrichment output.
- P2 incident prioritization.
- Enriched JSON security records.
- Automated incident registration.
- Incident register CSV output.

## Project Outcome

Successfully developed and validated a
context-aware Python security risk-scoring
framework within the DotsonLab enterprise
SOC environment.

The framework demonstrated the ability
to combine detection severity, internal
asset context, detection confidence,
and external reputation intelligence
into actionable security risk assessments.

Controlled testing demonstrated that
additional reputation context could
increase a security risk score from
60 to 85 and elevate its classification
from HIGH to CRITICAL.

The project also demonstrated successful
P2 incident prioritization and integration
with automated security incident tracking.

This capability establishes a foundation
for advanced SOC automation, risk-based
threat hunting, detection engineering,
and security orchestration.

## Future Development

- Automated risk-scoring unit tests.
- Automated regression testing.
- Risk threshold boundary testing.
- Dynamic asset inventory integration.
- Risk score normalization.
- Risk score calibration.
- Business impact scoring.
- Vulnerability severity integration.
- CVSS-based contextual enrichment.
- EPSS exploitation probability integration.
- CISA Known Exploited Vulnerabilities integration.
- Multi-provider threat intelligence.
- Risk-based alert deduplication.
- Risk-based incident escalation.
- Automated security metrics.
- SOC risk visualization dashboards.
- Microsoft Sentinel integration.
- Security orchestration playbooks.
- Analyst feedback-driven risk tuning.

## References

- Wazuh Documentation:
  https://documentation.wazuh.com/

- MITRE ATT&CK:
  https://attack.mitre.org/

- AbuseIPDB:
  https://www.abuseipdb.com/

- Python Documentation:
  https://docs.python.org/3/

- NIST Cybersecurity Framework:
  https://www.nist.gov/cyberframework

## Next Phase

Automated SOC Alert Enrichment and
Security Event Processing Pipeline.

---

Author: De'Angelo Dotson

Project: DotsonLab Enterprise SOC/SIEM Home Lab

Environment: Independent Cybersecurity Laboratory

Classification: Security Automation and Risk Assessment
