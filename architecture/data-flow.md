# Security Operations Data Flow

## Purpose

This document defines how security events move through the integrated security operations environment.

**Activity → Telemetry → Detection → Investigation → Response → Automation → Case management**

## High-Level Data Flow

```text
Controlled activity
Kali Linux or Windows endpoint
        ↓
Enterprise systems
Active Directory, Windows 11 and Windows Server
        ↓
Telemetry sources
Sysmon, Windows Security logs, PowerShell logs and Defender
        ↓
Collection and detection
Wazuh agent → Wazuh manager → decoders and rules
        ↓
Investigation
Alert review, event correlation, scope and impact assessment
        ↓
Enrichment and response
Threat intelligence checks, manual response or Tines workflow
        ↓
Case management
Investigation findings, ownership and remediation tracking
        ↓
Continuous improvement
Detection tuning, workflow updates and lessons learned
```

## Telemetry Sources

| Source | Security Data |
|---|---|
| Active Directory | Authentication, account and Kerberos activity |
| Sysmon | Process, network, registry, file and DNS events |
| PowerShell logging | Script blocks, modules and command execution |
| Windows Security logs | Logons, account activity and audit events |
| Microsoft Defender | Malware detection and remediation events |

## Detection Processing

Wazuh agents collect endpoint events and forward them to the Wazuh platform.

Wazuh decoders structure the event data, while detection rules evaluate the activity and generate alerts when defined conditions are met.

Telemetry ingestion alone is not treated as a confirmed detection. Detection is confirmed only when the relevant activity, event source and rule output are validated.

## Investigation and Response

The analyst reviews:

- Source and destination systems
- User and process context
- Event sequence and timestamps
- Detection rule information
- Threat-intelligence context
- Potential impact and scope

Response actions may include endpoint remediation, account review, alert escalation, documentation or automated handling through Tines.

## Automation and Case Management

Tines receives selected security alerts and supports enrichment, notification and response orchestration.

Investigation findings and remediation actions are recorded through case-management documentation, with Jira integration being developed.

## Feedback Loop

Investigation outcomes are used to improve:

- Detection rules
- Alert thresholds
- Telemetry coverage
- Automation logic
- Response procedures
- Project documentation
