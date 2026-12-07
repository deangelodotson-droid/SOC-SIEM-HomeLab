# Phase 14 — Digital Evidence Preservation, SHA-256 Hashing, and Evidence Integrity Validation

![Status](https://img.shields.io/badge/Status-Completed-success)
![Category](https://img.shields.io/badge/Category-Digital%20Forensics-red)
![Framework](https://img.shields.io/badge/Framework-DFIR-blue)
![Hashing](https://img.shields.io/badge/Hashing-SHA--256-orange)
![SIEM](https://img.shields.io/badge/SIEM-Wazuh-purple)
![Platform](https://img.shields.io/badge/Platform-Linux-yellow)
![Security](https://img.shields.io/badge/Security-Evidence%20Integrity-green)

## Executive Summary

Performed digital evidence integrity validation
within the DotsonLab enterprise SOC environment
using SHA-256 cryptographic hashing.

The project demonstrates the application of
digital forensic principles to security
operations, incident investigation, and
structured evidence management.

SHA-256 hash verification was successfully
performed, producing matching hash values
during laboratory validation.

The project establishes a foundation for
preserving security investigation records,
validating evidence integrity, detecting
unauthorized evidence modification, and
supporting Digital Forensics and Incident
Response (DFIR) workflows.

## Project Objectives

- Apply digital forensic evidence handling principles.
- Understand cryptographic evidence hashing.
- Generate SHA-256 hash values.
- Validate digital evidence integrity.
- Compare original and verification hash values.
- Identify potential evidence modification.
- Support security incident evidence preservation.
- Establish structured evidence management procedures.
- Understand chain of custody requirements.
- Integrate forensic principles with SOC operations.
- Develop repeatable evidence verification procedures.
- Support future automated forensic workflows.

## Technologies Utilized

| Technology | Purpose |
|---|---|
| SHA-256 | Cryptographic evidence integrity verification |
| Linux | Forensic analysis environment |
| Bash | Evidence verification commands |
| sha256sum | File hashing and verification |
| Python 3 | Potential evidence verification automation |
| Wazuh SIEM | Security event evidence |
| JSON | Structured incident records |
| JSONL | Enriched security alert records |
| CSV | Incident register records |
| jq | Structured evidence analysis |
| Active Directory | Authentication evidence |
| VMware ESXi | Virtualized investigation environment |
| GitHub | Technical documentation |

## Development Environment

| Component | Configuration |
|---|---|
| Investigation Environment | SOC-HOMELAB |
| Security Monitoring Platform | Wazuh |
| Automation Host | WAZUH01 |
| Operating System | Linux |
| Hashing Algorithm | SHA-256 |
| Hash Length | 256 Bits |
| Hexadecimal Hash Length | 64 Characters |
| Investigation Category | Digital Forensics and Incident Response |
| Associated Detection | Rule 100101 |
| Associated Incident | INC-20261123-8CF32ED1 |

The associated incident provides context for
the proposed evidence management workflow.

The exact files included in the original
hash verification test require confirmation
against retained laboratory evidence.

## Digital Forensics Concepts

Digital forensics involves the identification,
collection, preservation, examination,
analysis, and documentation of digital evidence.

Digital evidence may include:

- Operating system event logs.
- Authentication records.
- Network traffic captures.
- Security alert records.
- Files and directories.
- Disk images.
- Memory captures.
- Application logs.
- Incident investigation records.
- System configuration files.
- Threat intelligence records.

Evidence integrity is essential to establishing
whether collected digital information remains
consistent throughout an investigation.

## Digital Forensics and Incident Response

```mermaid
flowchart TD
    A["Security Event"] --> B["SIEM Detection"]
    B --> C["Security Alert"]
    C --> D["Incident Registration"]
    D --> E["Evidence Identification"]
    E --> F["Evidence Collection"]
    F --> G["SHA-256 Hash Generation"]
    G --> H["Evidence Preservation"]
    H --> I["Forensic Examination"]
    I --> J["Integrity Verification"]
    J --> K["Investigation Documentation"]
    K --> L["Incident Findings"]
```

This diagram represents a recommended
DFIR workflow incorporating the validated
hash verification capability.

Not every forensic workflow stage has
been independently completed within
this specific laboratory phase.

## Digital Evidence Integrity

Digital evidence integrity refers to the
preservation of evidence without unauthorized
or undocumented modification.

Integrity verification helps determine
whether evidence remains consistent
with a previously recorded state.

A cryptographic hash provides a
fixed-length representation of the
contents of a digital file.

Even a small modification to a file
will generally produce a substantially
different cryptographic hash value.

## Understanding Cryptographic Hashing

A cryptographic hash function processes
input data and generates a fixed-length
digest.

Important characteristics include:

- Deterministic output.
- Fixed-length digest.
- Resistance to preimage attacks.
- Resistance to second-preimage attacks.
- Resistance to collision attacks.
- Sensitivity to input modifications.

Cryptographic hashing is not encryption.

Hashing does not provide confidentiality
and is not designed to recover the
original input from the resulting digest.

## Hashing Algorithm Comparison

| Algorithm | Digest Length | Hex Characters | Security Consideration |
|---|---:|---:|---|
| MD5 | 128 bits | 32 | Collision resistance compromised |
| SHA-1 | 160 bits | 40 | Collision resistance compromised |
| SHA-256 | 256 bits | 64 | Appropriate modern integrity algorithm |
| SHA-384 | 384 bits | 96 | Modern cryptographic hash |
| SHA-512 | 512 bits | 128 | Modern cryptographic hash |

SHA-256 was utilized for the documented
laboratory evidence integrity validation.

## SHA-256 Evidence Verification Architecture

```mermaid
flowchart TD
    A["Collected Evidence File"] --> B["Generate SHA-256 Hash"]
    B --> C["Record Baseline Hash"]
    C --> D["Preserve Evidence"]
    D --> E["Generate Verification Hash"]
    E --> F{"Hashes Match?"}
    F -->|Yes| G["Integrity Check Passed"]
    F -->|No| H["Integrity Check Failed"]
    G --> I["Document Verification Result"]
    H --> J["Investigate Evidence Discrepancy"]
    J --> I
```

Matching hashes provide strong evidence
that the file contents remain consistent
with the recorded baseline.

They do not independently establish
the authenticity, origin, or lawful
acquisition of the evidence.

## Security Incident Evidence Sources

The DotsonLab SOC environment contains
multiple potential sources of digital
investigation evidence.

| Evidence Source | Investigation Value |
|---|---|
| Wazuh Security Alerts | Original detection information |
| Windows Security Logs | Authentication activity |
| Active Directory Records | User and computer account context |
| Enriched JSONL Records | Contextual security intelligence |
| Incident JSON Records | Structured investigation information |
| CSV Incident Register | Incident tracking history |
| Python Risk-Scoring Output | Risk assessment context |
| MITRE ATT&CK Mapping | Threat behavior classification |
| System Logs | Infrastructure activity |
| Configuration Files | Security configuration context |

These sources represent available or
potential investigation artifacts.

The original hash test artifact inventory
requires additional verification.

## Relevant SOC Evidence Locations

### Original Wazuh Security Alerts

```text
/var/ossec/logs/alerts/alerts.json
```

### Enriched Security Records

```text
~/soc-automation/threat-intelligence/logs/enriched_alerts.jsonl
```

### Individual Incident Record

```text
~/soc-automation/threat-intelligence/incidents/INC-20261123-8CF32ED1.json
```

### Centralized Incident Register

```text
~/soc-automation/threat-intelligence/incidents/incident_register.csv
```

These files provide potential sources
for structured security evidence
collection and preservation.

## Proposed Evidence Management Structure

```text
soc-automation/
└── threat-intelligence/
    ├── scripts/
    ├── logs/
    ├── incidents/
    └── evidence/
        └── INC-20261123-8CF32ED1/
            ├── originals/
            ├── working-copies/
            ├── hashes/
            │   └── SHA256SUMS.txt
            ├── chain-of-custody/
            │   └── custody_log.csv
            └── reports/
                └── evidence_validation.md
```

This directory structure represents
a proposed evidence management design.

The complete directory structure has
not been verified as implemented
within the original laboratory.

## Evidence Collection Procedures

A structured evidence collection
procedure should include:

1. Identify the relevant security incident.
2. Identify potential evidence sources.
3. Record the original evidence location.
4. Record the collection date and time.
5. Document the acquisition method.
6. Preserve a stable evidence copy.
7. Generate a baseline cryptographic hash.
8. Record the resulting hash value.
9. Create a working copy for analysis.
10. Verify evidence integrity.
11. Document all evidence handling activities.

Live security logs may change during
collection.

A stable export or documented snapshot
should be used when establishing a
repeatable evidence hash baseline.

## Representative SHA-256 Validation Procedure

The following commands illustrate
a repeatable Linux evidence verification
workflow.

They are representative procedures
rather than a verbatim reconstruction
of the original terminal session.

### Step 1 — Navigate to the Incident Directory

```bash
cd ~/soc-automation/threat-intelligence/incidents
```

### Step 2 — Identify the Evidence File

```bash
ls -lh INC-20261123-8CF32ED1.json
```

### Step 3 — Generate the SHA-256 Hash

```bash
sha256sum INC-20261123-8CF32ED1.json
```

### Step 4 — Record the Baseline Hash

```bash
sha256sum INC-20261123-8CF32ED1.json > SHA256SUMS.txt
```

### Step 5 — Review the Recorded Hash

```bash
cat SHA256SUMS.txt
```

### Step 6 — Verify File Integrity

```bash
sha256sum -c SHA256SUMS.txt
```

### Expected Successful Verification

```text
INC-20261123-8CF32ED1.json: OK
```

The expected output illustrates a
successful integrity check.

The original terminal output and
complete hash digest remain pending
for supporting evidence documentation.

## Representative Evidence Copy Validation

The following procedure demonstrates
how an original evidence artifact
and a working copy can be compared.

### Create Evidence Directories

```bash
mkdir -p ~/soc-evidence/originals
mkdir -p ~/soc-evidence/working-copies
```

### Preserve an Incident Record

```bash
cp -p \
~/soc-automation/threat-intelligence/incidents/INC-20261123-8CF32ED1.json \
~/soc-evidence/originals/
```

### Create a Working Copy

```bash
cp -p \
~/soc-evidence/originals/INC-20261123-8CF32ED1.json \
~/soc-evidence/working-copies/
```

### Generate the Original Evidence Hash

```bash
sha256sum \
~/soc-evidence/originals/INC-20261123-8CF32ED1.json
```

### Generate the Working Copy Hash

```bash
sha256sum \
~/soc-evidence/working-copies/INC-20261123-8CF32ED1.json
```

### Compare the Hash Values

Matching SHA-256 digests provide
strong evidence that the two files
contain identical data.

These commands illustrate file-level
evidence copying.

They do not represent a complete
forensic disk acquisition procedure
or guarantee preservation of every
filesystem metadata attribute.

## Observed Evidence Integrity Validation

During laboratory testing, SHA-256
hash values were generated and
compared.

The resulting hash values matched.

### Validation Results

| Validation Component | Observed Result |
|---|---|
| Hashing Algorithm | SHA-256 |
| Initial Hash Generation | Successful |
| Verification Hash Generation | Successful |
| Hash Comparison | Matching |
| Evidence Integrity Check | Passed |
| Original Hash Digest | Supporting evidence pending |
| Exact Artifact Inventory | Requires verification |

The matching hash values demonstrate
successful integrity verification
for the data included in the test.

## Evidence Integrity Interpretation

| Verification Result | Interpretation |
|---|---|
| Matching Hashes | File contents are consistent with the baseline |
| Different Hashes | File contents differ from the baseline |
| Missing Hash | Integrity cannot be verified against a baseline |
| Invalid Manifest | Verification information requires investigation |
| Unavailable Evidence | Evidence cannot currently be examined |

A hash mismatch does not automatically
establish malicious evidence tampering.

Possible causes include:

- Authorized file modification.
- Accidental changes.
- File corruption.
- Incomplete copying.
- Incorrect file selection.
- Incorrect baseline hash.
- Unauthorized modification.

Additional investigation is required
to determine the cause.

## Recommended Evidence Modification Test

A controlled modification test can
demonstrate how cryptographic hashing
detects changes in file contents.

This test should only be performed
using disposable test files.

### Create a Test File

```bash
printf 'Original laboratory evidence\n' > integrity_test.txt
```

### Record the Baseline Hash

```bash
sha256sum integrity_test.txt > integrity_test.sha256
```

### Verify the Original File

```bash
sha256sum -c integrity_test.sha256
```

### Expected Result

```text
integrity_test.txt: OK
```

### Modify the Disposable Test File

```bash
printf 'Controlled test modification\n' >> integrity_test.txt
```

### Repeat Integrity Verification

```bash
sha256sum -c integrity_test.sha256
```

### Expected Result

```text
integrity_test.txt: FAILED
```

This procedure represents a recommended
future negative test.

Successful mismatch detection has not
been independently verified in the
retained laboratory results.

Original incident evidence should
never be modified for testing.

## Chain of Custody

Chain of custody documents the
possession, handling, transfer,
storage, and examination of
digital evidence.

A complete chain of custody helps
establish accountability throughout
an investigation.

### Recommended Chain of Custody Fields

| Field | Purpose |
|---|---|
| Evidence ID | Unique evidence reference |
| Incident ID | Associated security incident |
| Description | Identification of collected evidence |
| Source Location | Original evidence location |
| Collected By | Individual responsible for acquisition |
| Collection Timestamp | Date and time of collection |
| Acquisition Method | Procedure used to collect evidence |
| SHA-256 Hash | Recorded integrity baseline |
| Storage Location | Evidence preservation location |
| Transferred From | Previous evidence custodian |
| Transferred To | Receiving evidence custodian |
| Transfer Timestamp | Date and time of transfer |
| Action Performed | Description of evidence handling |
| Verification Result | Integrity verification outcome |
| Notes | Additional investigation context |

These fields represent a recommended
chain of custody documentation model.

A completed formal chain of custody
record has not yet been verified
for the laboratory incident.

## Proposed Evidence Register

| Evidence ID | Artifact | Investigation Purpose |
|---|---|---|
| EVID-001 | Wazuh alert export | Original detection evidence |
| EVID-002 | Enriched alert record | Threat and risk context |
| EVID-003 | Incident JSON record | Structured incident evidence |
| EVID-004 | Incident register export | Incident tracking evidence |
| EVID-005 | SHA-256 manifest | Evidence integrity verification |
| EVID-006 | Windows security event export | Authentication investigation |
| EVID-007 | Investigation report | Analyst findings |

These identifiers are proposed
examples and do not represent
confirmed collected evidence items.

## Evidence Preservation Workflow

```mermaid
flowchart TD
    A["Identify Relevant Evidence"] --> B["Document Source"]
    B --> C["Acquire Stable Evidence Copy"]
    C --> D["Generate Baseline SHA-256"]
    D --> E["Record Evidence Metadata"]
    E --> F["Preserve Original Copy"]
    F --> G["Create Working Copy"]
    G --> H["Verify Working Copy Hash"]
    H --> I{"Integrity Verified?"}
    I -->|Yes| J["Perform Analysis"]
    I -->|No| K["Investigate Discrepancy"]
    J --> L["Document Findings"]
    K --> L
    L --> M["Maintain Evidence Records"]
```

This workflow represents recommended
forensic evidence handling procedures.

## Representative Python Evidence Hashing

The following Python example illustrates
a potential automation capability for
future evidence integrity verification.

It is not a verified component of
the original laboratory implementation.

```python
import hashlib
from pathlib import Path


def calculate_sha256(file_path):
    sha256 = hashlib.sha256()

    with Path(file_path).open("rb") as evidence:
        for block in iter(
            lambda: evidence.read(1024 * 1024),
            b""
        ):
            sha256.update(block)

    return sha256.hexdigest()


def verify_integrity(file_path, expected_hash):
    actual_hash = calculate_sha256(file_path)

    return {
        "file": str(file_path),
        "algorithm": "SHA-256",
        "expected_hash": expected_hash,
        "actual_hash": actual_hash,
        "integrity_verified":
            actual_hash.lower() == expected_hash.lower()
    }
```

### Potential Automation Benefits

- Repeatable evidence hashing.
- Structured verification results.
- Large-file processing.
- Automated integrity comparisons.
- Integration with incident records.
- Automated evidence verification reports.

Production implementations should
also include exception handling,
input validation, trusted manifest
storage, and appropriate audit logging.

## Integration with SOC Incident Management

The evidence preservation framework
can support the existing automated
incident management capabilities.

```mermaid
flowchart LR
    A["Wazuh Alert"] --> B["Alert Enrichment"]
    B --> C["Risk Assessment"]
    C --> D["Incident Registration"]
    D --> E["Evidence Collection"]
    E --> F["SHA-256 Hashing"]
    F --> G["Evidence Preservation"]
    G --> H["Forensic Investigation"]
    H --> I["Incident Report"]
```

The integration illustrates how
digital forensic principles can
complement the existing SOC
automation framework.

Automated evidence collection and
hashing remain future integration
objectives.

## Associated Security Incident Context

| Attribute | Value |
|---|---|
| Incident ID | INC-20261123-8CF32ED1 |
| Detection Rule | 100101 |
| Detection Category | Authentication Security |
| Target Account | siemtest |
| MITRE Technique | T1110 |
| Technique Name | Brute Force |
| MITRE Tactic | Credential Access |
| Risk Score | 60 |
| Risk Classification | HIGH |
| Incident Priority | P2 |
| Recorded Incident Status | OPEN |

The incident originated from authorized
laboratory authentication testing.

The evidence integrity validation
capability provides a foundation
for preserving related investigation
artifacts.

## Digital Forensics Tool Reference

| Tool | Forensic Application |
|---|---|
| sha256sum | File integrity verification |
| Autopsy | Disk and filesystem examination |
| Volatility | Memory forensics |
| Wireshark | Network traffic analysis |
| FTK Imager | Forensic acquisition and examination |
| Guymager | Forensic disk imaging |
| Sleuth Kit | Filesystem forensic analysis |
| ExifTool | File metadata examination |
| Plaso | Forensic timeline generation |
| Timesketch | Timeline analysis |
| Magnet AXIOM | Digital evidence examination |
| Cellebrite | Mobile device forensic workflows |

These tools represent relevant
digital forensic technologies.

Their inclusion does not indicate
that every tool was utilized during
this project phase.

## Related Digital Forensics Training

Previous hands-on cybersecurity
training at NGT Academy included
digital forensic investigation concepts
and practical laboratory activities.

Relevant training areas included:

- Digital evidence acquisition.
- Disk imaging.
- Memory forensics.
- RAM analysis.
- Deleted file recovery.
- Filesystem examination.
- Network forensics.
- Packet analysis.
- Digital investigation methodology.

Relevant tools included:

- Autopsy.
- Volatility.
- Wireshark.

This project extends those forensic
concepts into a security operations
and incident management environment.

## Forensic Investigation Principles

### Evidence Integrity

Preserve and verify evidence against
a trusted baseline.

### Evidence Authenticity

Document the origin and acquisition
method of collected artifacts.

### Repeatability

Maintain procedures that allow
verification to be reproduced.

### Documentation

Record investigation activities,
observations, and conclusions.

### Accountability

Maintain records of evidence
possession and handling.

### Evidence Confidentiality

Restrict access to sensitive
investigation information.

### Analyst Objectivity

Distinguish observed evidence
from assumptions and conclusions.

## Security and Privacy Considerations

- Protect original digital evidence.
- Perform analysis on working copies.
- Restrict evidence directory permissions.
- Protect cryptographic hash manifests.
- Record evidence acquisition timestamps.
- Maintain evidence handling documentation.
- Protect sensitive authentication records.
- Remove internal network details from
  public portfolio artifacts.
- Avoid publishing passwords or API keys.
- Preserve original unredacted evidence
  in authorized storage.
- Generate separate hashes for sanitized
  public evidence copies.
- Avoid unsupported forensic conclusions.
- Maintain appropriate evidence retention
  and access control policies.

Redacting or sanitizing evidence changes
its contents and therefore its hash.

Public evidence copies should be clearly
identified as derived artifacts rather
than original forensic evidence.

## Evidence Integrity Limitations

Cryptographic hashing provides an
important evidence verification capability,
but it has limitations.

A matching hash does not independently:

- Prove who created the evidence.
- Establish when the evidence was created.
- Establish lawful evidence acquisition.
- Prove that evidence was not modified
  before the baseline hash was generated.
- Establish a complete chain of custody.
- Confirm malicious activity.
- Establish the identity of a threat actor.
- Guarantee the authenticity of a hash
  manifest that was itself modified.

Hash verification should be combined
with appropriate evidence handling,
documentation, access controls, and
investigative procedures.

## Validation Results

| Validation Activity | Result |
|---|---|
| SHA-256 Hash Generation | Successful |
| Hash Comparison | Successful |
| Matching Hash Values | Validated |
| Evidence Integrity Verification | Passed |
| Original Evidence Hash Publication | Pending |
| Formal Chain of Custody | Proposed |
| Automated Evidence Collection | Planned |
| Python Evidence Hashing Automation | Proposed |
| Controlled Hash Mismatch Testing | Planned |
| Automated Evidence Manifest Generation | Planned |
| Centralized Forensic Evidence Repository | Planned |
| Automated DFIR Reporting | Planned |

## Technical Accomplishments

- Applied cryptographic hashing to
  digital evidence integrity validation.
- Successfully generated and compared
  SHA-256 hash values.
- Verified matching cryptographic hashes.
- Demonstrated file integrity verification
  within a cybersecurity laboratory.
- Connected digital forensic concepts
  with security incident investigation.
- Documented evidence preservation procedures.
- Developed a proposed chain of custody model.
- Identified relevant SOC investigation artifacts.
- Designed a proposed evidence management structure.
- Documented evidence verification limitations.
- Established a foundation for automated
  forensic evidence integrity monitoring.

## Skills Demonstrated

- Digital forensics
- Digital Forensics and Incident Response
- Cryptographic hashing
- SHA-256 integrity verification
- Digital evidence preservation concepts
- Evidence handling procedures
- Chain of custody principles
- Linux command-line operations
- Security event analysis
- Incident investigation
- SOC operations
- Evidence documentation
- Forensic methodology
- Security data management
- Investigation reporting
- Technical documentation

## Supporting Evidence

Original screenshots and sanitized
validation records will be added
when available.

Planned supporting evidence includes:

- SHA-256 hash generation output.
- Original hash verification results.
- Matching hash values.
- Evidence file identification.
- Evidence collection documentation.
- Security alert records.
- Incident JSON records.
- Incident register exports.
- Evidence integrity validation screenshots.

Additional future evidence may include:

- Completed chain of custody records.
- Automated evidence hashing output.
- Controlled hash mismatch testing.
- Evidence preservation directory structure.
- Forensic investigation reports.

## Project Limitations

- Original SHA-256 digest values require
  retrieval from retained evidence.
- Exact hashed artifact names require
  verification.
- Formal chain of custody documentation
  has not been independently validated.
- Automated evidence hashing remains
  a future development objective.
- Automated evidence collection has not
  been established.
- Full forensic disk acquisition was
  not performed during this phase.
- Memory acquisition was not performed
  during this phase.
- Enterprise forensic evidence management
  remains a future objective.
- Hash verification does not independently
  establish evidence authenticity or origin.

## Project Outcome

Successfully demonstrated SHA-256
cryptographic evidence integrity
verification within the DotsonLab
security operations environment.

Matching hash values validated the
consistency of the data included
in the laboratory integrity test.

The project connects digital forensic
principles with security monitoring,
incident management, evidence handling,
and structured investigation procedures.

This capability establishes a foundation
for advanced Digital Forensics and
Incident Response workflows, automated
evidence preservation, and forensic
investigation documentation.

## Future Development

- Automated SHA-256 evidence hashing.
- Automated evidence collection.
- Evidence manifest generation.
- Trusted hash manifest storage.
- Digitally signed evidence manifests.
- Automated chain of custody records.
- Centralized forensic evidence repository.
- Windows security event export automation.
- Network packet capture preservation.
- Forensic disk image acquisition.
- Memory acquisition and analysis.
- Autopsy filesystem investigations.
- Volatility memory investigations.
- Wireshark network forensic investigations.
- File metadata analysis.
- Deleted file recovery.
- Forensic timeline generation.
- Automated incident evidence packaging.
- Evidence access audit logging.
- Automated evidence integrity monitoring.
- DFIR investigation dashboards.
- Automated forensic report generation.

## References

- NIST Guide to Integrating Forensic
  Techniques into Incident Response:
  https://csrc.nist.gov/pubs/sp/800/86/final

- NIST Secure Hash Standard:
  https://csrc.nist.gov/pubs/fips/180-4/upd1/final

- NIST Incident Response:
  https://csrc.nist.gov/pubs/sp/800/61/r3/final

- GNU SHA-2 Utilities:
  https://www.gnu.org/software/coreutils/manual/html_node/sha2-utilities.html

- Python Hashlib Documentation:
  https://docs.python.org/3/library/hashlib.html

- Wazuh Documentation:
  https://documentation.wazuh.com/

- Autopsy:
  https://www.autopsy.com/

- Volatility Foundation:
  https://volatilityfoundation.org/

- Wireshark:
  https://www.wireshark.org/

## Next Phase

End-to-End SOC Incident Investigation,
Threat Analysis, and Incident Response Reporting.

---

Author: De'Angelo Dotson

Project: DotsonLab Enterprise SOC/SIEM Home Lab

Environment: Independent Cybersecurity Laboratory

Classification: Digital Forensics and Incident Response
