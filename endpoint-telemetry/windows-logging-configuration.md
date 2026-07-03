# Windows Logging Configuration

## Purpose

This document records the Windows security logging baseline configured on the Windows 11 domain-joined endpoint.

The configuration improves visibility into PowerShell execution, authentication, account activity and process creation so that events can be forwarded to Wazuh for detection engineering and incident investigation.

**Windows activity → Security telemetry → Wazuh ingestion → Detection → Investigation → Response**

## Target System

| Item | Value |
|---|---|
| Operating system | Windows 11 Enterprise |
| Hostname | `DESKTOP-QKT6LKD` |
| Domain | `cyber-lab.local` |
| Host-only IP | `192.168.56.20` |
| Role | Domain-joined monitored endpoint |

## Logging Controls

| Control | Status | Security value |
|---|---|---|
| PowerShell Script Block Logging | Enabled | Captures executed PowerShell script content |
| PowerShell Module Logging | Enabled | Records module and pipeline activity |
| PowerShell Transcription | Enabled | Creates session-level PowerShell records |
| Windows Security Auditing | Enabled | Captures authentication, account and group activity |
| Process Creation Auditing | Enabled | Records process creation events |
| Command-Line Process Auditing | Enabled | Adds command-line arguments to process events |

## PowerShell Script Block Logging

Script Block Logging records PowerShell script content in:

```text
Microsoft-Windows-PowerShell/Operational
```

The principal event used for investigation is:

| Event ID | Description |
|---:|---|
| 4104 | PowerShell script block content |

This telemetry supports analysis of encoded commands, download activity, execution chains and suspicious administrative scripts.

## PowerShell Module Logging

Module Logging records PowerShell module and pipeline execution.

Relevant records are written to the PowerShell Operational channel and provide additional context when script content alone is insufficient.

## PowerShell Transcription

PowerShell Transcription creates text-based records of interactive and scripted PowerShell sessions.

Transcripts provide supporting evidence for:

- Commands entered
- Command output
- Session timing
- User context
- Host context

Transcript files must not be published if they contain credentials, tokens or other sensitive information.

## Windows Security Auditing

The audit baseline supports collection of security-relevant activity including:

- Successful and failed logons
- Account logon activity
- Account lockouts
- User-account management
- Security-group management
- Process creation
- Privilege use
- Kerberos authentication activity

Common investigation event IDs include:

| Event ID | Description |
|---:|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4688 | New process created |
| 4720 | User account created |
| 4728 | Member added to a global security group |
| 4732 | Member added to a local security group |
| 4740 | User account locked out |
| 4768 | Kerberos authentication ticket requested |
| 4769 | Kerberos service ticket requested |

The presence of an event does not by itself confirm malicious activity. Event context, sequence and detection logic must be validated.

## Process Command-Line Logging

Command-line auditing extends process-creation records with the arguments supplied when a process starts.

This improves investigation of:

- PowerShell execution
- Native Windows command-line tools
- Account and group discovery
- Network discovery
- Download and execution activity
- Suspicious parent-child process relationships

Command lines may contain sensitive values. Public evidence must be reviewed and redacted before publication.

## Wazuh Collection

The Wazuh agent is configured to collect relevant Windows channels, including:

```text
Security
System
Application
Microsoft-Windows-PowerShell/Operational
Microsoft-Windows-Sysmon/Operational
```

This allows Windows security and PowerShell telemetry to be searched, correlated and evaluated centrally.

Telemetry visibility in Wazuh is treated as ingestion validation. A confirmed detection requires:

- Controlled activity
- Relevant Windows event evidence
- A matching detection rule or alert
- Analyst validation of the event context

## Detection Engineering Relevance

| MITRE ATT&CK technique | Telemetry relevance |
|---|---|
| `T1059.001 PowerShell` | Script block, module, transcription and process records |
| `T1087 Account Discovery` | Process and PowerShell command activity |
| `T1069 Permission Groups Discovery` | Group-enumeration commands and account-management events |
| `T1110 Brute Force` | Failed logons and account-lockout activity |
| `T1078 Valid Accounts` | Successful logons and account context |
| `T1558.003 Kerberoasting` | Kerberos service-ticket activity |
| `T1046 Network Service Discovery` | Process and command-line execution evidence |

These mappings describe telemetry and investigation coverage. Confirmed detection claims are documented only after controlled activity and rule output are validated.

## Validation

The following controls were validated:

- PowerShell Script Block Logging enabled
- PowerShell Module Logging enabled
- PowerShell Transcription enabled
- Security audit policy configured
- Process creation auditing enabled
- Command-line capture enabled
- Relevant Windows channels configured for Wazuh collection

Raw validation output is stored at:

```text
endpoint-telemetry/evidence/windows11-powershell-security-logging.txt
```

## Security Scope

All logging configuration and validation were performed inside the controlled, non-production lab.
