# Phase 08 — Wazuh Service Recovery and SIEM Infrastructure Troubleshooting

![Status](https://img.shields.io/badge/Status-Recovered-success)
![SIEM](https://img.shields.io/badge/SIEM-Wazuh-blue)
![Category](https://img.shields.io/badge/Category-Infrastructure%20Troubleshooting-red)
![Platform](https://img.shields.io/badge/Platform-Linux-orange)
![Operations](https://img.shields.io/badge/Operations-Service%20Recovery-green)
![Availability](https://img.shields.io/badge/Security-Operational%20Resilience-blue)

## Executive Summary

Investigated and recovered a Wazuh SIEM service
disruption within the DotsonLab enterprise SOC
environment.

The Wazuh Manager experienced a startup failure
associated with a service startup timeout and
incomplete initialization of internal processes.

The investigation included Linux service analysis,
system resource utilization, internal Wazuh process
inspection, detection rule validation, operational
log analysis, and post-recovery security testing.

Additional troubleshooting addressed Wazuh API
authentication failures and administrative access
recovery.

Security monitoring and automation operations
were subsequently restored.

This project demonstrates practical experience
maintaining the availability and operational
resilience of critical security infrastructure.

## Incident Overview

| Attribute | Details |
|---|---|
| Incident Date | November 17, 2026 |
| Incident Category | Security Infrastructure Availability |
| Affected System | WAZUH01 |
| Affected Service | wazuh-manager |
| Operating System | Linux |
| Hypervisor | VMware ESXi |
| Primary Symptom | Service Startup Timeout |
| Startup Timeout | 45 Seconds |
| Secondary Issue | Incomplete Process Initialization |
| Additional Issue | API Authentication Failure |
| Recovery Status | Restored |
| Root Cause | Not Conclusively Established |
| Environment | SOC-HOMELAB |

The API authentication issue represents an
additional troubleshooting activity and is not
established as the cause of the Manager outage.

## Project Objectives

- Investigate Wazuh Manager startup failures.
- Identify affected internal Wazuh processes.
- Analyze Linux system resource utilization.
- Investigate service startup timeouts.
- Validate custom detection rule configuration.
- Review operational and system logs.
- Restore centralized security monitoring.
- Investigate Wazuh API authentication failures.
- Validate post-recovery security operations.
- Confirm security automation functionality.
- Document operational lessons learned.
- Develop repeatable SIEM recovery procedures.

## Technologies Utilized

| Technology | Purpose |
|---|---|
| Wazuh Manager | Security event processing |
| Wazuh Indexer | Security alert indexing |
| Wazuh Dashboard | Security monitoring interface |
| Wazuh API | Programmatic management |
| Linux | Server administration |
| systemd | Service management |
| journalctl | System service log analysis |
| Bash | Administrative troubleshooting |
| SSH | Remote server administration |
| XML | Detection rule configuration |
| JSON | Structured alert analysis |
| jq | Security data filtering |
| Python | Security automation |
| VMware ESXi | Virtual infrastructure |
| Active Directory | Authentication test environment |

## Operational Security Impact

A SIEM service disruption may reduce visibility
into security activity across monitored systems.

Potential operational impacts include:

- Delayed security event processing.
- Reduced centralized monitoring visibility.
- Delayed security alert generation.
- Interrupted authentication monitoring.
- Delayed threat detection.
- Interrupted automated alert enrichment.
- Delayed incident registration.
- Potential security monitoring gaps.
- Reduced analyst situational awareness.

The exact amount of delayed or lost telemetry
was not independently quantified during
this laboratory incident.

## SIEM Infrastructure Dependencies

```mermaid
flowchart TD
    A["VMware ESXi"] --> B["Linux SIEM Server"]
    B --> C["System Resources"]
    C --> D["Wazuh Manager"]
    E["Windows Domain Controller"] --> D
    F["Windows Workstation"] --> D
    D --> G["Event Processing"]
    G --> H["Detection Rules"]
    H --> I["Security Alerts"]
    I --> J["Wazuh Indexer"]
    J --> K["Wazuh Dashboard"]
    I --> L["Python Automation"]
    L --> M["Risk Scoring"]
    M --> N["Incident Tracking"]
    D --> O["Wazuh API"]
```

## Initial Incident Symptoms

During routine laboratory operations, the
Wazuh Manager failed to complete its startup
sequence within the configured service timeout.

Observed symptoms included:

- Wazuh Manager startup failure.
- Service startup timeout.
- Incomplete internal process initialization.
- Security monitoring disruption.
- Reduced availability of SIEM functionality.

The initial investigation focused on determining
whether the failure originated from system
resources, configuration errors, internal
processes, or service dependencies.

## Investigation Methodology

### 1. Review Service Status

Examined the Wazuh Manager service status
to identify startup failure conditions.

```bash
sudo systemctl status wazuh-manager
```

Reviewed the configured service startup timeout.

```bash
sudo systemctl show wazuh-manager \
-p TimeoutStartUSec
```

Observed configuration:

```text
TimeoutStartUSec=45s
```

This established that the Manager had a
45-second configured startup timeout.

The timeout describes the observed failure
condition but does not independently identify
the underlying root cause.

### 2. Investigate Internal Wazuh Processes

Reviewed the operational status of individual
Wazuh components.

```bash
sudo /var/ossec/bin/wazuh-control status
```

The investigation identified a mixture of
running and non-running internal processes.

## Observed Internal Process Status

### Running Processes

| Process | Function |
|---|---|
| wazuh-analysisd | Security event analysis |
| wazuh-remoted | Agent communication |
| wazuh-logcollector | Log collection |
| wazuh-syscheckd | File integrity monitoring |
| wazuh-execd | Active response execution |
| wazuh-db | Internal database operations |
| wazuh-authd | Agent registration |
| wazuh-apid | API services |
| wazuh-monitord | Internal monitoring |

### Non-Running Processes

| Process | Function |
|---|---|
| wazuh-modulesd | Wazuh module management |
| wazuh-clusterd | Cluster communication |
| wazuh-maild | Email alert delivery |
| wazuh-integratord | External integrations |
| wazuh-csyslogd | Syslog alert forwarding |

These observations represent a snapshot taken
during troubleshooting.

Some Wazuh processes are optional and may
remain stopped when their associated features
are not configured.

A non-running optional process does not
independently indicate a service failure.

The incomplete initialization of required
components remained a primary investigation
consideration.

### 3. Analyze System Resource Utilization

Reviewed available memory and swap utilization
to evaluate potential resource constraints.

```bash
free -h
```

## Observed Memory Utilization

| Resource | Observed Value |
|---|---|
| Total Physical Memory | 7.2 GiB |
| Used Physical Memory | 3.6 GiB |
| Free Physical Memory | 440 MiB |
| Total Swap | 4.0 GiB |
| Used Swap | 1.9 GiB |

Approximately 50 percent of physical memory
was reported as used.

Approximately 48 percent of configured swap
was reported as used.

The swap utilization and limited free memory
warranted additional investigation into
potential resource pressure.

However, Linux uses available memory for
filesystem caching, and low free memory
alone does not establish memory exhaustion.

The available evidence did not conclusively
establish memory pressure as the cause of
the Wazuh startup failure.

### Additional Resource Investigation Commands

The following commands represent useful
procedures for extending the investigation.

#### Review Running Processes

```bash
top
```

#### Review Memory-Intensive Processes

```bash
ps aux --sort=-%mem | head -15
```

#### Review Filesystem Capacity

```bash
df -h
```

#### Review System Load

```bash
uptime
```

#### Review Memory and Swap Activity

```bash
vmstat 1 5
```

#### Investigate Kernel Memory Errors

```bash
sudo journalctl -k | grep -Ei \
'out of memory|oom|killed process'
```

These additional commands are documented
as recommended troubleshooting procedures
rather than verified historical outputs.

### 4. Validate Custom Detection Configuration

Investigated whether custom XML detection
rules were preventing successful Wazuh
Manager initialization.

```bash
sudo /var/ossec/bin/wazuh-analysisd -t
```

## Validation Result

| Validation Activity | Result |
|---|---|
| Custom Rule Configuration Test | Passed |
| Analysis Engine Configuration Test | Passed |
| Reported Configuration Errors | None |

The analysis engine configuration test
completed without reported errors.

This reduced the likelihood that a detectable
analysis engine configuration error was
responsible for the startup failure.

It did not rule out every possible Wazuh
configuration or dependency issue.

### 5. Investigate System and Operational Logs

Reviewed available logging sources to
identify service initialization errors.

#### Review Wazuh Manager Journal

```bash
sudo journalctl -u wazuh-manager -n 100 --no-pager
```

#### Review Current Boot Service Logs

```bash
sudo journalctl -u wazuh-manager -b --no-pager
```

#### Review Wazuh Operational Logs

```bash
sudo tail -n 100 /var/ossec/logs/ossec.log
```

#### Monitor Operational Logs

```bash
sudo tail -F /var/ossec/logs/ossec.log
```

An initial journal query returned no
useful entries during troubleshooting.

This demonstrated the importance of
reviewing multiple logging sources rather
than relying on a single service journal.

## Root Cause Investigation

| Potential Cause | Investigation Result |
|---|---|
| Service Startup Timeout | Confirmed failure condition |
| Incomplete Process Initialization | Observed |
| Resource Pressure | Possible contributing factor |
| Custom XML Syntax Error | No error reported during validation |
| Internal Process Dependency Failure | Investigation consideration |
| Disk Capacity Exhaustion | Not independently established |
| Kernel Out-of-Memory Event | Not independently established |
| API Authentication Failure | Separate observed issue |

The definitive root cause was not
conclusively established from the
available laboratory evidence.

The successful restoration of service
availability does not independently
prove that a permanent root cause
remediation was completed.

## Service Recovery Methodology

The following workflow documents the
general recovery approach and provides
a repeatable operational runbook.

```mermaid
flowchart TD
    A["Wazuh Manager Startup Failure"] --> B["Review Service Status"]
    B --> C["Inspect Startup Timeout"]
    C --> D["Review Internal Processes"]
    D --> E["Analyze System Resources"]
    E --> F["Validate Detection Configuration"]
    F --> G{"Configuration Valid?"}
    G -->|No| H["Correct Configuration"]
    H --> F
    G -->|Yes| I["Review Operational Logs"]
    I --> J["Controlled Service Recovery"]
    J --> K{"Service Available?"}
    K -->|No| L["Continue Root Cause Investigation"]
    L --> D
    K -->|Yes| M["Validate Agent Connectivity"]
    M --> N["Validate Alert Generation"]
    N --> O["Validate Security Automation"]
    O --> P["Document Recovery Results"]
```

## Recovery Runbook

The following commands provide a
representative service recovery procedure.

They should be executed only after
reviewing service status and preserving
relevant troubleshooting evidence.

### Stop the Affected Service

```bash
sudo systemctl stop wazuh-manager
```

### Validate Detection Configuration

```bash
sudo /var/ossec/bin/wazuh-analysisd -t
```

### Start the Wazuh Manager

```bash
sudo systemctl start wazuh-manager
```

### Verify Service Availability

```bash
sudo systemctl is-active wazuh-manager
```

### Verify Internal Process Status

```bash
sudo /var/ossec/bin/wazuh-control status
```

### Review Recent Service Logs

```bash
sudo journalctl -u wazuh-manager \
-n 50 --no-pager
```

### Verify Agent Registration

```bash
sudo /var/ossec/bin/agent_control -l
```

### Verify Supporting Services

```bash
sudo systemctl status wazuh-indexer
sudo systemctl status wazuh-dashboard
sudo systemctl status filebeat
```

The exact sequence of corrective actions
that restored the historical outage has
not been independently reconstructed.

## Wazuh API Authentication Troubleshooting

During additional laboratory integration
activities, the Wazuh API returned an
HTTP 401 authentication error.

### Observed Error

```text
HTTP 401 Unauthorized
```

### Investigation Considerations

- Invalid authentication credentials.
- Expired authentication tokens.
- Missing authorization headers.
- Incorrect authentication endpoint.
- API service availability.
- Incorrect request configuration.

An HTTP 401 response indicates that
the request lacks valid authentication
credentials for the requested resource.

It does not independently establish
that the Wazuh API service is unavailable.

### Recovery Outcome

API access was subsequently restored,
allowing security integration and
automation activities to continue.

Authentication credentials, API tokens,
and sensitive configuration values are
excluded from public documentation.

## Administrative Access Recovery

Additional laboratory troubleshooting
included recovery of administrative
access to the Wazuh Dashboard.

Following credential recovery,
administrative access was restored.

This reinforced the importance of:

- Secure credential management.
- Documented administrative recovery procedures.
- Role-based access control.
- Secure password storage.
- Controlled administrative access.
- Protecting authentication tokens.

## Post-Recovery Security Validation

Following restoration of Wazuh services,
security monitoring and automation
activities were resumed.

Validation activities included:

- Reviewing Wazuh service availability.
- Reviewing endpoint monitoring status.
- Validating detection configuration.
- Resuming authentication security testing.
- Reviewing structured security alerts.
- Executing Python enrichment procedures.
- Validating automated risk scoring.
- Confirming incident registration.

### Monitor Security Alerts

```bash
sudo tail -n 0 -F /var/ossec/logs/alerts/alerts.json |
jq --unbuffered -c '{
    timestamp,
    agent: .agent.name,
    rule_id: .rule.id,
    description: .rule.description
}'
```

### Monitor Custom Authentication Detection

```bash
sudo tail -n 0 -F /var/ossec/logs/alerts/alerts.json |
jq --unbuffered -c '
select((.rule.id | tostring) == "100101") |
{
    timestamp,
    agent: .agent.name,
    rule_id: .rule.id,
    event_id: .data.win.system.eventID,
    description: .rule.description
}'
```

## Post-Recovery Validation Results

| Capability | Result |
|---|---|
| Wazuh Manager Availability | Restored |
| Administrative Dashboard Access | Restored |
| API Authentication | Restored |
| Detection Configuration Validation | Passed |
| Custom Detection Capability | Previously and subsequently validated |
| Python Alert Enrichment | Successfully resumed |
| Automated Risk Scoring | Successfully validated |
| Automated Incident Registration | Successfully validated |
| Complete Historical Telemetry Recovery | Not independently verified |

## Observed Downstream Security Automation Results

Subsequent laboratory testing demonstrated
that security automation functionality
was operational.

| Attribute | Observed Value |
|---|---|
| Custom Rule ID | 100101 |
| MITRE Technique | T1110 |
| Technique Name | Brute Force |
| Risk Score | 60 |
| Risk Classification | HIGH |
| Incident Priority | P2 |
| Incident Status | OPEN |

These results demonstrate successful
downstream automation testing following
restoration of the laboratory environment.

They do not independently establish
that every security event generated
during the outage was recovered.

## Incident Recovery Timeline

The following represents a reconstructed
sequence of troubleshooting activities.

| Sequence | Activity | Result |
|---|---|---|
| 01 | Wazuh Manager startup attempted | Startup failure |
| 02 | Service configuration reviewed | 45-second timeout identified |
| 03 | Internal processes inspected | Partial initialization observed |
| 04 | System resources reviewed | Memory and swap utilization recorded |
| 05 | Detection configuration tested | Validation passed |
| 06 | Operational logs investigated | Limited initial journal evidence |
| 07 | Recovery activities performed | Service restored |
| 08 | Additional API issue investigated | API access restored |
| 09 | Security automation resumed | Successful execution |
| 10 | Incident tracking validated | Incident record generated |

Exact recovery timestamps and outage
duration require verification against
the original system logs.

## Operational Resilience Architecture

```mermaid
flowchart LR
    A["Infrastructure Health Monitoring"] --> B["Service Failure Detection"]
    B --> C["Troubleshooting"]
    C --> D["Service Recovery"]
    D --> E["Telemetry Validation"]
    E --> F["Detection Validation"]
    F --> G["Automation Validation"]
    G --> H["SOC Operational Readiness"]
    H --> I["Lessons Learned"]
    I --> A
```

## Lessons Learned

### 1. Service Availability Is a Security Requirement

Security monitoring depends on the
availability of the infrastructure
responsible for collecting and analyzing
security telemetry.

### 2. Service Status Alone Is Insufficient

A running service does not independently
establish that event collection, detection,
indexing, and automation are functioning.

End-to-end validation is necessary.

### 3. Resource Utilization Requires Context

Memory and swap utilization must be
evaluated alongside available memory,
system load, process activity, and
historical performance.

### 4. Configuration Validation Reduces Risk

Validating custom detection configuration
before restarting services can reduce
configuration-related operational failures.

### 5. Multiple Logging Sources Are Necessary

System journals, application logs,
internal process status, and security
alert records provide complementary
troubleshooting information.

### 6. Authentication Errors Require Separate Analysis

API authentication failures should be
distinguished from service availability
and network connectivity failures.

### 7. Recovery Does Not Prove Root Cause

Restoring a service establishes operational
recovery but does not necessarily identify
or permanently resolve the underlying cause.

### 8. Post-Recovery Validation Is Essential

Security monitoring recovery should include
agent connectivity, alert generation,
detection functionality, and downstream
automation testing.

## Recommended Preventive Controls

| Control | Security Benefit |
|---|---|
| Service Health Monitoring | Earlier failure detection |
| Resource Utilization Monitoring | Identification of capacity constraints |
| Configuration Backups | Faster recovery |
| Detection Configuration Validation | Reduced configuration-related failures |
| Version-Controlled Configuration | Change tracking |
| Agent Connectivity Monitoring | Endpoint visibility |
| API Health Checks | Integration availability |
| Secure Credential Management | Administrative access resilience |
| Alert Pipeline Monitoring | Detection of telemetry interruptions |
| Recovery Runbooks | Repeatable troubleshooting |
| End-to-End Detection Testing | Security monitoring assurance |
| Virtual Machine Backups | Infrastructure recovery |

These controls represent recommended
improvements and are not all currently
implemented within the laboratory.

## Technical Accomplishments

- Investigated a Wazuh Manager startup failure.
- Identified the configured service startup timeout.
- Analyzed internal Wazuh process status.
- Evaluated Linux memory and swap utilization.
- Validated custom detection rule configuration.
- Investigated service and application logs.
- Restored centralized security monitoring operations.
- Recovered administrative dashboard access.
- Resolved API authentication access issues.
- Resumed Python security automation activities.
- Validated downstream risk-scoring functionality.
- Confirmed automated incident registration.
- Documented operational recovery procedures.
- Identified opportunities for infrastructure
  resilience and preventive monitoring.

## Skills Demonstrated

- SIEM infrastructure administration
- Linux system administration
- Security infrastructure troubleshooting
- systemd service management
- Application log analysis
- Resource utilization analysis
- Memory and swap investigation
- Service dependency analysis
- XML configuration validation
- API authentication troubleshooting
- Security monitoring recovery
- Operational resilience
- Detection engineering validation
- Security automation testing
- Incident documentation
- Root cause analysis methodology
- Technical runbook development

## Supporting Evidence

Original screenshots and sanitized
operational records will be added
when available.

Planned evidence includes:

- Wazuh Manager startup failure.
- Service startup timeout configuration.
- Internal Wazuh process status.
- Linux memory and swap utilization.
- Analysis engine validation results.
- Operational log investigation.
- Wazuh API authentication error.
- Restored dashboard access.
- Post-recovery security alerts.
- Python enrichment results.
- Automated incident registration.

## Investigation Limitations

- Definitive root cause was not established.
- Exact outage duration was not recorded.
- Historical telemetry loss was not quantified.
- Original screenshots remain pending.
- The exact successful recovery command
  sequence has not been independently verified.
- Formal recovery time objectives have not
  been established.
- High-availability failover was not tested.
- Disaster recovery exercises remain planned.

## Project Outcome

Successfully restored security monitoring
and automation operations within the
DotsonLab enterprise SOC environment.

The investigation demonstrated practical
experience diagnosing service failures,
analyzing Linux system resources,
validating security configurations,
investigating authentication issues,
and confirming downstream security
automation functionality.

This project establishes a foundation
for maintaining resilient security
infrastructure and supporting continuous
SOC operations.

## Future Development

- Automated Wazuh service health monitoring.
- Automated API availability checks.
- Python infrastructure health-check scripts.
- Resource utilization alerting.
- Automated configuration backups.
- Detection rule regression testing.
- SIEM availability dashboards.
- Telemetry gap detection.
- Prometheus and Grafana integration.
- High-availability architecture.
- Disaster recovery testing.
- Recovery time objective measurement.
- Recovery point objective measurement.
- Automated operational incident reporting.

## References

- Wazuh Documentation:
  https://documentation.wazuh.com/

- Wazuh Server Administration:
  https://documentation.wazuh.com/current/user-manual/

## Next Phase

MITRE ATT&CK Framework Integration and
Automated Threat Classification.

---

Author: De'Angelo Dotson

Project: DotsonLab Enterprise SOC/SIEM Home Lab

Environment: Independent Cybersecurity Laboratory

Classification: Security Infrastructure Operations
