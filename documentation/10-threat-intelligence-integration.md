# Phase 10 — Automated Threat Intelligence and IP Reputation Analysis

![Status](https://img.shields.io/badge/Status-Completed-success)
![Category](https://img.shields.io/badge/Category-Cyber%20Threat%20Intelligence-red)
![Language](https://img.shields.io/badge/Language-Python-blue)
![Intelligence](https://img.shields.io/badge/Intelligence-AbuseIPDB-orange)
![SIEM](https://img.shields.io/badge/SIEM-Wazuh-blue)
![OSINT](https://img.shields.io/badge/OSINT-IP%20Reputation-purple)
![Automation](https://img.shields.io/badge/Security-Automated%20Enrichment-green)

## Executive Summary

Developed and integrated automated cyber threat
intelligence capabilities within the DotsonLab
enterprise SOC environment using Python and
AbuseIPDB.

The project extends Wazuh security alerts with
IP reputation information, asset identification,
MITRE ATT&CK classifications, and contextual
security risk assessments.

The threat intelligence integration provides
additional investigative context for suspicious
network and authentication activity.

Controlled testing demonstrated that IP reputation
scores could influence automated risk classification
and security incident prioritization.

This capability establishes a foundation for
intelligence-driven threat hunting, automated
alert triage, and SOC security operations.

## Project Objectives

- Integrate external cyber threat intelligence.
- Implement API-based IP reputation analysis.
- Extract source IP addresses from security alerts.
- Evaluate IP abuse confidence scores.
- Integrate reputation information with risk scoring.
- Support intelligence-driven security investigations.
- Reduce repetitive manual reputation lookups.
- Improve security alert investigation context.
- Protect API credentials.
- Establish reusable threat intelligence components.
- Develop automated incident prioritization capabilities.

## Technologies Utilized

| Technology | Purpose |
|---|---|
| AbuseIPDB | IP reputation intelligence |
| Python 3 | Security automation |
| REST API | Threat intelligence integration |
| HTTPS | Encrypted API communication |
| JSON | Structured intelligence data |
| Wazuh SIEM | Security alert generation |
| MITRE ATT&CK | Adversary behavior classification |
| Linux | Automation hosting environment |
| Bash | Script execution and administration |
| jq | Structured alert analysis |
| Active Directory | Authentication telemetry |
| VMware ESXi | Virtualized security infrastructure |
| GitHub | Technical documentation |

## Cyber Threat Intelligence Concepts

Cyber Threat Intelligence provides contextual
information about potential threats, adversary
behavior, suspicious infrastructure, and
security-related activity.

Threat intelligence can support:

- Security alert investigation.
- Threat hunting.
- Incident response.
- Detection engineering.
- Infrastructure reputation analysis.
- Security risk assessment.
- Identification of suspicious activity.
- Investigation prioritization.

Threat intelligence should be evaluated alongside
internal security telemetry and operational context.

An unfavorable reputation score does not
independently establish malicious activity
or confirm an organizational compromise.

## Threat Intelligence Architecture

```mermaid
flowchart TD
    A["Windows Security Telemetry"] --> B["Wazuh SIEM"]
    B --> C["Security Alert"]
    C --> D["Python Enrichment Engine"]
    D --> E["Extract Source IP"]
    E --> F["IP Address Classification"]
    F --> G["Internal Asset Identification"]
    F --> H["Public IP Reputation Lookup"]
    H --> I["AbuseIPDB API"]
    I --> J["Reputation Intelligence"]
    D --> K["MITRE ATT&CK Enrichment"]
    G --> L["Risk Scoring Engine"]
    J --> L
    K --> L
    L --> M["Risk Classification"]
    M --> N["Incident Priority"]
    N --> O["Incident Registration"]
    O --> P["SOC Analyst Investigation"]
```

The architecture illustrates the implemented
enrichment capabilities and recommended
IP classification controls.

## Development Environment

| Component | Configuration |
|---|---|
| Automation Host | WAZUH01 |
| Programming Language | Python 3 |
| Operating System | Linux |
| SIEM Platform | Wazuh |
| Intelligence Provider | AbuseIPDB |
| Intelligence Type | IP Reputation |
| Data Format | JSON |
| Environment | SOC-HOMELAB |
| Primary Detection | Rule 100101 |
| MITRE Technique | T1110 |

## AbuseIPDB Integration

AbuseIPDB provides IP reputation information
based on reported abusive activity.

Reported activity may include:

- Brute-force authentication attempts.
- Network scanning.
- Spam activity.
- Web application attacks.
- Exploitation attempts.
- Suspicious network connections.
- Other reported abusive behavior.

The intelligence provider returns contextual
information that can assist security analysts
during investigations.

## Threat Intelligence Data Reference

| Data Field | Investigation Value |
|---|---|
| ipAddress | IP address being investigated |
| abuseConfidenceScore | Confidence associated with reported abuse |
| totalReports | Number of abuse reports |
| countryCode | Reported geographic context |
| isp | Internet service provider |
| domain | Associated domain information |
| usageType | Infrastructure usage classification |
| lastReportedAt | Most recent reported abuse |
| isPublic | Public IP classification |
| isWhitelisted | Whitelist status, when available |
| isTor | Tor infrastructure indication |

These fields represent information available
through the AbuseIPDB API.

Not every field has been independently
validated within the original laboratory
enrichment implementation.

## Threat Intelligence API Architecture

```mermaid
sequenceDiagram
    participant W as Wazuh
    participant P as Python Enrichment
    participant A as AbuseIPDB
    participant R as Risk Scoring
    participant I as Incident Tracker

    W->>P: Security alert
    P->>P: Extract source IP
    P->>A: Authorized reputation request
    A-->>P: JSON reputation response
    P->>R: Reputation and detection context
    R-->>P: Risk score and classification
    P->>I: Enriched security alert
    I-->>P: Incident tracking result
```

Public IP reputation requests should only
be performed for appropriate globally
routable addresses.

## API Integration Reference

| Attribute | Configuration |
|---|---|
| Provider | AbuseIPDB |
| API Version | Version 2 |
| Endpoint | /api/v2/check |
| Request Method | GET |
| Authentication | API Key |
| Response Format | JSON |
| Transport Security | HTTPS |

API keys and sensitive configuration
information are excluded from this
public documentation.

## IP Address Classification

Correctly classifying an IP address is
important before performing an external
reputation lookup.

### Private IPv4 Address Ranges

| Network | CIDR | Address Classification |
|---|---|---|
| 10.0.0.0 | /8 | Private |
| 172.16.0.0 | /12 | Private |
| 192.168.0.0 | /16 | Private |

Private addresses should generally be
investigated using internal asset inventory,
authentication records, DHCP information,
and endpoint telemetry rather than public
IP reputation services.

### Public IP Addresses

Globally routable public IP addresses may
be investigated using external threat
intelligence providers.

### Additional Address Considerations

- Loopback addresses.
- Link-local addresses.
- Multicast addresses.
- Reserved addresses.
- Unspecified addresses.
- IPv6 addresses.
- Invalid IP address values.
- Missing source address information.

IP address classification is a recommended
control for improving the reliability and
privacy of the enrichment pipeline.

## Representative Python IP Classification

The following implementation illustrates
a recommended validation control.

It is a reconstructed example rather than
a verbatim copy of the original script.

```python
import ipaddress


def classify_ip(value):
    try:
        address = ipaddress.ip_address(value)
    except (ValueError, TypeError):
        return "INVALID"

    if address.is_loopback:
        return "LOOPBACK"

    if address.is_link_local:
        return "LINK_LOCAL"

    if address.is_multicast:
        return "MULTICAST"

    if address.is_unspecified:
        return "UNSPECIFIED"

    if address.is_global:
        return "PUBLIC"

    if address.is_private:
        return "PRIVATE_OR_SPECIAL_USE"

    return "NON_GLOBAL"
```

Only appropriate public addresses should
proceed to an external reputation lookup.

## Representative AbuseIPDB API Integration

The following example demonstrates a secure
approach to implementing IP reputation
requests using Python.

This example is not a verbatim copy of
the original laboratory implementation.

```python
import os
import ipaddress
import requests


def check_ip(ip_address):
    try:
        address = ipaddress.ip_address(ip_address)
    except (ValueError, TypeError):
        return {
            "status": "invalid_ip",
            "abuse_confidence_score": None
        }

    if not address.is_global or address.is_multicast:
        return {
            "status": "lookup_skipped",
            "abuse_confidence_score": None
        }

    api_key = os.getenv("ABUSEIPDB_API_KEY")

    if not api_key:
        return {
            "status": "missing_api_key",
            "abuse_confidence_score": None
        }

    url = "https://api.abuseipdb.com/api/v2/check"

    headers = {
        "Accept": "application/json",
        "Key": api_key
    }

    params = {
        "ipAddress": str(address),
        "maxAgeInDays": 90
    }

    try:
        response = requests.get(
            url,
            headers=headers,
            params=params,
            timeout=10
        )

        response.raise_for_status()

        data = response.json()["data"]

        return {
            "status": "success",
            "ip_address": str(address),
            "abuse_confidence_score":
                data.get("abuseConfidenceScore"),
            "total_reports":
                data.get("totalReports"),
            "country_code":
                data.get("countryCode"),
            "isp":
                data.get("isp"),
            "last_reported_at":
                data.get("lastReportedAt")
        }

    except (requests.RequestException,
            ValueError, KeyError):

        return {
            "status": "lookup_failed",
            "abuse_confidence_score": None
        }
```

### Implementation Design Considerations

- Validate IP addresses before API requests.
- Avoid unnecessary private IP lookups.
- Store API credentials securely.
- Use encrypted HTTPS communication.
- Configure request timeouts.
- Handle unsuccessful API responses.
- Return structured intelligence data.
- Distinguish missing intelligence from
  a reputation score of zero.
- Avoid exposing credentials in logs.
- Support downstream security automation.

The original laboratory source code will
be published after review and sanitization.

## Secure API Credential Management

API credentials should never be hardcoded
into publicly accessible source code.

Recommended credential protection methods
include:

- Environment variables.
- Restricted configuration files.
- Dedicated secret management systems.
- API key rotation.
- Access control.
- GitHub secret scanning.
- Repository push protection.

### Recommended Git Ignore Configuration

```gitignore
.env
.env.*
!.env.example
secrets.json
credentials.json
*.key
__pycache__/
*.pyc
```

This configuration represents a recommended
repository protection control.

## Abuse Confidence Score

The AbuseIPDB abuse confidence score provides
a reputation indicator on a scale of 0 to 100.

Higher values indicate stronger confidence
associated with reported abusive activity.

### Illustrative Analyst Interpretation

| Score Range | Suggested Investigation Context |
|---|---|
| 0 | No abuse confidence indicated |
| 1-24 | Limited reputation concern |
| 25-49 | Additional investigation warranted |
| 50-74 | Elevated reputation concern |
| 75-100 | High reputation concern |

These ranges represent illustrative analyst
interpretations rather than official
AbuseIPDB severity categories or verified
DotsonLab scoring thresholds.

A score of zero does not establish that
an IP address is safe.

## Integration with Wazuh Security Alerts

The Python security automation framework
extracts relevant information from
structured Wazuh alert records.

Relevant fields include:

| Alert Field | Purpose |
|---|---|
| rule.id | Detection identification |
| rule.level | Detection severity |
| agent.name | Monitored asset |
| timestamp | Investigation timeline |
| data.win.eventdata.ipAddress | Source IP investigation |
| data.win.eventdata.targetUserName | Affected account |
| data.win.system.eventID | Windows security event |

Field availability depends on the
underlying security event and decoder.

## Security Alert Enrichment Workflow

```mermaid
flowchart TD
    A["Receive Wazuh Alert"] --> B["Extract Security Attributes"]
    B --> C["Validate Source IP"]
    C --> D{"Appropriate Public IP?"}
    D -->|Yes| E["Query AbuseIPDB"]
    D -->|No| F["Use Internal Asset Context"]
    E --> G{"Intelligence Available?"}
    G -->|Yes| H["Extract Reputation Score"]
    G -->|No| I["Mark Intelligence Unavailable"]
    F --> J["Contextual Risk Assessment"]
    H --> J
    I --> J
    B --> K["MITRE ATT&CK Classification"]
    K --> J
    J --> L["Generate Enriched Alert"]
    L --> M["Assign Incident Priority"]
    M --> N["Incident Tracking"]
```

This workflow includes recommended
validation and error-handling controls
for future pipeline improvements.

## Automated Risk Scoring Integration

Threat intelligence was integrated into
the DotsonLab contextual risk-scoring
framework.

Relevant risk assessment inputs included:

- Wazuh detection severity.
- Asset criticality.
- Detection confidence.
- MITRE ATT&CK context.
- IP reputation information.

IP reputation provides an additional
contextual factor rather than replacing
internal security event analysis.

## Observed Reputation Risk Testing

Controlled laboratory testing evaluated
the effect of different abuse confidence
scores on security risk classification.

### Test 01 — Reputation Score of Zero

| Attribute | Test Result |
|---|---|
| Base Risk Score | 60 |
| Abuse Confidence Score | 0 |
| Additional Reputation Points | 0 |
| Final Risk Score | 60 |
| Risk Classification | HIGH |

### Test 02 — Elevated Reputation Score

| Attribute | Test Result |
|---|---|
| Base Risk Score | 60 |
| Abuse Confidence Score | 85 |
| Additional Reputation Points | 25 |
| Final Risk Score | 85 |
| Risk Classification | CRITICAL |

These results demonstrate the behavior
of the custom reputation risk function
using controlled test inputs.

The abuse confidence score of 85 was
a test value and does not establish
that a real external IP address was
confirmed malicious.

## Risk Classification Comparison

```mermaid
flowchart TD
    A["Base Risk Score: 60"] --> B["Reputation Score: 0"]
    A --> C["Reputation Score: 85"]
    B --> D["Additional Points: 0"]
    C --> E["Additional Points: 25"]
    D --> F["Final Score: 60"]
    E --> G["Final Score: 85"]
    F --> H["HIGH Risk"]
    G --> I["CRITICAL Risk"]
```

## Representative Risk Test Records

### Baseline Reputation Test

```json
{
  "test_type": "controlled_reputation_test",
  "base_risk_score": 60,
  "abuse_confidence_score": 0,
  "reputation_points": 0,
  "final_risk_score": 60,
  "risk_level": "HIGH"
}
```

### Elevated Reputation Test

```json
{
  "test_type": "controlled_reputation_test",
  "base_risk_score": 60,
  "abuse_confidence_score": 85,
  "reputation_points": 25,
  "final_risk_score": 85,
  "risk_level": "CRITICAL"
}
```

These JSON records reconstruct the
observed test values for documentation.

They are not original exported API
responses or unmodified alert records.

## Internal Asset Intelligence

External IP reputation is only one
component of a security investigation.

Internal asset context provides additional
information about systems involved in
security events.

### Observed Asset Classification

| Attribute | Value |
|---|---|
| Asset Name | WIN11-01 |
| Operating System | Windows 11 |
| Asset Role | Domain-Joined Workstation |
| Asset Criticality | MEDIUM |
| Environment | SOC-HOMELAB |

Internal network addresses have been
excluded from public documentation.

### Internal Asset Investigation Sources

- Wazuh agent identifiers.
- Endpoint hostnames.
- Active Directory computer objects.
- DHCP lease information.
- DNS records.
- Authentication logs.
- Asset inventory.
- Network infrastructure logs.

## Threat Intelligence Investigation Scenario

A custom Wazuh authentication detection
generates an alert associated with
repeated Kerberos authentication failures.

The enrichment framework evaluates
available information including:

- Source system identity.
- Target account.
- Detection severity.
- MITRE ATT&CK classification.
- Asset criticality.
- Detection confidence.
- Available IP reputation information.

### Observed Laboratory Alert Context

| Attribute | Value |
|---|---|
| Rule ID | 100101 |
| Rule Severity | 10 |
| Target Account | siemtest |
| MITRE Technique | T1110 |
| MITRE Technique Name | Brute Force |
| MITRE Tactic | Credential Access |
| Asset Criticality | MEDIUM |
| Detection Confidence | MEDIUM |
| Risk Score | 60 |
| Risk Classification | HIGH |
| Incident Priority | P2 |

The alert was generated through authorized
laboratory testing.

The recorded risk score does not establish
a confirmed unauthorized compromise.

## Threat Intelligence Triage Procedure

When investigating a suspicious IP address:

1. Validate the IP address format.
2. Determine whether the address is public
   or associated with internal infrastructure.
3. Identify the affected asset.
4. Review the originating security alert.
5. Examine relevant authentication activity.
6. Review available IP reputation information.
7. Evaluate the age and context of abuse reports.
8. Correlate intelligence with internal telemetry.
9. Investigate related security events.
10. Assess potential organizational impact.
11. Assign an appropriate investigation priority.
12. Document findings and intelligence limitations.

## API Error Handling Reference

| Condition | Recommended Handling |
|---|---|
| HTTP 200 | Process successful response |
| HTTP 400 | Validate request parameters |
| HTTP 401 | Review authentication credentials |
| HTTP 403 | Review access permissions |
| HTTP 429 | Respect API rate limits |
| HTTP 500 | Handle provider-side errors |
| Request Timeout | Record lookup failure |
| Invalid IP | Skip external request |
| Private IP | Use internal asset intelligence |
| Missing API Key | Record configuration issue |
| Missing Reputation Data | Mark intelligence unavailable |

These conditions represent recommended
resilience and error-handling controls.

They are not all confirmed historical
errors encountered during development.

## Threat Intelligence Quality Considerations

### Intelligence Timeliness

IP reputation may change over time.

Historical abuse reports should be
evaluated alongside recent activity.

### Shared Infrastructure

An IP address may represent shared
hosting, cloud services, proxies,
VPN infrastructure, or network
address translation.

### False Positives

Reported abuse does not independently
prove that a specific observed connection
was malicious.

### False Negatives

An IP address without reported abuse
may still be associated with malicious
or previously unreported activity.

### Attribution Limitations

IP reputation does not independently
identify a specific attacker or establish
the identity of a threat actor.

### Intelligence Availability

API failures, rate limits, and missing
data must not be interpreted as evidence
that an IP address is safe.

## Security and Privacy Considerations

- Protect API credentials.
- Avoid publishing authentication tokens.
- Sanitize exported security records.
- Avoid unnecessary disclosure of internal
  network addresses.
- Validate IP addresses before external queries.
- Use encrypted API communication.
- Respect intelligence provider usage limits.
- Avoid automated attribution based solely
  on IP reputation.
- Preserve the distinction between observed
  intelligence and simulated test values.
- Require appropriate analyst review before
  recommending containment actions.

## Validation Results

| Validation Activity | Result |
|---|---|
| AbuseIPDB Integration | Implemented |
| Python IP Reputation Function | Implemented |
| Reputation Risk Function | Tested |
| Abuse Confidence Score 0 | Validated |
| Abuse Confidence Score 85 | Validated |
| HIGH Risk Classification | Validated |
| CRITICAL Risk Classification | Validated |
| Wazuh Alert Enrichment | Implemented |
| MITRE ATT&CK Integration | Implemented |
| Incident Tracking Integration | Implemented |
| Comprehensive API Error Testing | Planned |
| Automated Intelligence Caching | Planned |
| Multiple Intelligence Providers | Planned |

## Technical Accomplishments

- Integrated external IP reputation intelligence.
- Developed Python-based security enrichment.
- Incorporated AbuseIPDB into the SOC framework.
- Evaluated abuse confidence scores.
- Integrated reputation context with risk scoring.
- Validated controlled reputation risk scenarios.
- Demonstrated HIGH and CRITICAL risk classifications.
- Integrated threat intelligence with MITRE ATT&CK.
- Combined external reputation with internal
  asset identification.
- Supported automated security alert prioritization.
- Established reusable intelligence integration
  capabilities.
- Documented intelligence quality and attribution
  limitations.
- Identified opportunities for improved API
  resilience and credential protection.

## Skills Demonstrated

- Cyber Threat Intelligence
- Open-source intelligence analysis
- IP reputation investigation
- REST API integration
- Python programming
- JSON processing
- Security automation
- SIEM alert enrichment
- Threat hunting
- Detection engineering
- Network security analysis
- Asset identification
- Risk assessment
- Incident prioritization
- API credential management concepts
- Intelligence quality assessment
- Technical documentation

## Supporting Evidence

Original source code, screenshots, and
sanitized validation records will be
added when available.

Planned evidence includes:

- AbuseIPDB integration source code.
- Sanitized API response examples.
- Python reputation lookup results.
- Reputation score validation output.
- Baseline risk score testing.
- Elevated reputation risk testing.
- HIGH risk classification output.
- CRITICAL risk classification output.
- Enriched Wazuh alert records.
- MITRE ATT&CK enrichment results.
- Automated incident tracking records.

## Project Limitations

- Current intelligence integration focuses
  primarily on IP reputation.
- Reputation test scores include controlled
  input values.
- Comprehensive external intelligence coverage
  has not been established.
- Formal intelligence accuracy measurements
  remain planned.
- Automated intelligence caching has not
  been independently validated.
- Comprehensive API failure testing remains
  planned.
- Original source code requires review
  before public release.
- IP reputation does not independently
  establish malicious intent.
- Automated containment is not established.

## Future Threat Intelligence Development

| Intelligence Platform | Potential Application |
|---|---|
| VirusTotal | File, URL, domain and IP intelligence |
| AlienVault OTX | Community threat intelligence |
| MISP | Threat intelligence management |
| OpenCTI | Structured intelligence management |
| URLhaus | Malicious URL intelligence |
| MalwareBazaar | Malware sample intelligence |
| GreyNoise | Internet scanning context |
| Shodan | Internet-exposed infrastructure research |
| Censys | Internet asset research |
| ThreatFox | Indicator intelligence |

These platforms represent future integration
opportunities rather than currently
implemented capabilities.

## Future Automation Development

- Multi-provider intelligence correlation.
- Domain reputation analysis.
- URL reputation analysis.
- File hash reputation analysis.
- Automated indicator extraction.
- STIX 2.1 intelligence processing.
- TAXII intelligence ingestion.
- Threat intelligence caching.
- API rate-limit management.
- Automated intelligence expiration.
- Intelligence confidence scoring.
- Indicator lifecycle management.
- Intelligence-driven threat-hunting queries.
- Automated detection rule recommendations.
- Microsoft Sentinel threat intelligence integration.
- Intelligence visualization dashboards.

## Project Outcome

Successfully integrated automated IP reputation
analysis into the DotsonLab security automation
environment.

The project demonstrated the ability to combine
external threat intelligence with internal
security telemetry, asset identification,
MITRE ATT&CK classifications, and contextual
risk assessment.

Controlled testing validated the ability of
reputation intelligence to influence security
risk classifications.

This capability establishes a foundation for
intelligence-driven threat hunting, automated
SOC investigations, and advanced security
alert prioritization.

## References

- AbuseIPDB:
  https://www.abuseipdb.com/

- AbuseIPDB API Documentation:
  https://docs.abuseipdb.com/

- MITRE ATT&CK:
  https://attack.mitre.org/

- Wazuh Documentation:
  https://documentation.wazuh.com/

- Python IP Address Documentation:
  https://docs.python.org/3/library/ipaddress.html

## Next Phase

Python-Based Automated Risk Scoring and
Security Incident Prioritization.

---

Author: De'Angelo Dotson

Project: DotsonLab Enterprise SOC/SIEM Home Lab

Environment: Independent Cybersecurity Laboratory

Classification: Cyber Threat Intelligence and Security Automation
