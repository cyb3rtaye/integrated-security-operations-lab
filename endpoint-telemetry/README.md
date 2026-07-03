# Endpoint Telemetry Engineering

## Overview

This module documents the endpoint telemetry baseline implemented on the Windows 11 domain-joined workstation.

The purpose of this phase is to ensure that security-relevant activity generates sufficient evidence for centralised monitoring, detection engineering and incident investigation.

**Endpoint activity → Telemetry generation → Wazuh ingestion → Detection → Investigation → Response**

## Target Endpoint

| Item | Value |
|---|---|
| Operating system | Windows 11 Enterprise |
| Hostname | `DESKTOP-QKT6LKD` |
| Domain | `cyber-lab.local` |
| Host-only IP | `192.168.56.20` |
| Role | Domain-joined monitored endpoint |

## Implemented Telemetry Sources

| Telemetry source | Status | Security value |
|---|---|---|
| Sysmon | Completed | Captures process, network, registry, file and DNS activity |
| PowerShell Script Block Logging | Completed | Records executed PowerShell script content |
| PowerShell Module Logging | Completed | Records PowerShell module and pipeline activity |
| PowerShell Transcription | Completed | Creates session-level PowerShell execution records |
| Windows Security Auditing | Completed | Captures authentication, account, group and process events |
| Process Command-Line Logging | Completed | Records command-line arguments for process creation |
| Wazuh collection | Completed baseline | Forwards selected Windows telemetry to the central detection platform |

## Documentation

| File | Description |
|---|---|
| [Sysmon Installation](sysmon-installation.md) | Sysmon deployment, configuration and local validation |
| [Windows Logging Configuration](windows-logging-configuration.md) | PowerShell logging and Windows audit-policy configuration |
| [Sysmon Evidence](evidence/windows11-sysmon-installation.txt) | Raw installation and validation output |
| [PowerShell and Security Logging Evidence](evidence/windows11-powershell-security-logging.txt) | Raw logging-configuration evidence |

## Sysmon Coverage

Sysmon provides high-fidelity endpoint visibility across:

- Process creation
- Network connections
- DNS queries
- Registry modifications
- File creation
- Image and driver loading
- Process access
- Process termination

This telemetry supports investigation of execution, persistence, discovery, credential access and command-and-control activity.

## Windows and PowerShell Logging Coverage

The Windows logging baseline provides visibility into:

- PowerShell command and script execution
- Script block content
- Module activity
- PowerShell session transcripts
- Successful and failed authentication
- Account logon activity
- Account lockouts
- User and group management
- Process creation
- Command-line arguments

## Detection Engineering Relevance

This telemetry baseline supports future and validated detection use cases including:

| MITRE ATT&CK technique | Telemetry relevance |
|---|---|
| `T1059.001 PowerShell` | Script block, module, transcription and process events |
| `T1087 Account Discovery` | Process and PowerShell execution records |
| `T1069 Permission Groups Discovery` | Group-enumeration commands and script activity |
| `T1110 Brute Force` | Authentication failure and account-lockout events |
| `T1078 Valid Accounts` | Successful logons and account activity |
| `T1046 Network Service Discovery` | Process and network-connection telemetry |
| `T1105 Ingress Tool Transfer` | Network, process and file-creation activity |
| `T1036 Masquerading` | Process names, paths, hashes and command lines |
| `T1204 User Execution` | Process creation and parent-child process relationships |

These mappings describe telemetry and investigation coverage. A technique is only treated as detected after the related activity, event source and detection rule have been validated.

## Validation Status

The following have been confirmed:

- Sysmon is installed and generating local events
- PowerShell security logging is enabled
- Windows Security auditing is configured
- Process command-line logging is enabled
- The Wazuh agent is configured to collect relevant Windows channels
- Windows endpoint telemetry is visible in the central Wazuh environment

## Evidence Standard

Technical claims in this module are supported by:

- Raw command output
- Windows event data
- Configuration records
- Wazuh telemetry
- Screenshots referenced by related detection and validation documents

## Security Scope

All telemetry generation and testing is restricted to the controlled, non-production lab.
