# Sysmon Installation and Validation

## Purpose

This document records the deployment and validation of Sysmon on the Windows 11 domain-joined workstation.

Sysmon provides high-fidelity endpoint telemetry that supports centralised monitoring, detection engineering and incident investigation.

**Endpoint activity → Sysmon telemetry → Wazuh ingestion → Detection → Investigation → Response**

## Target System

| Item | Value |
|---|---|
| Operating system | Windows 11 Enterprise |
| Hostname | `DESKTOP-QKT6LKD` |
| Domain | `cyber-lab.local` |
| Host-only IP | `192.168.56.20` |
| Role | Domain-joined monitored endpoint |

## Components

| Component | Function |
|---|---|
| Sysmon | Generates detailed Windows endpoint telemetry |
| SwiftOnSecurity configuration | Provides a defensive Sysmon logging baseline |
| Windows Event Log | Stores Sysmon operational events |
| Wazuh agent | Forwards selected Sysmon events to the central detection platform |

## Installation Location

Sysmon was installed from:

```text
C:\Tools\Sysmon
```

## Deployment Summary

The deployment process included:

1. Downloading and extracting Sysmon to the Windows endpoint.
2. Placing the defensive Sysmon configuration in the installation directory.
3. Installing Sysmon with the configuration and accepting the licence agreement.
4. Confirming that the Sysmon service was running.
5. Validating the Sysmon Operational event channel.
6. Confirming that endpoint events were generated locally.
7. Configuring the Wazuh agent to collect the Sysmon Operational channel.

## Event Channel

Sysmon records events in:

```text
Microsoft-Windows-Sysmon/Operational
```

This channel is collected by the Wazuh agent for centralised analysis.

## Validated Event Types

The following Sysmon event IDs were observed during local validation:

| Event ID | Event type | Security value |
|---:|---|---|
| 1 | Process creation | Captures executable, parent process, command line and hash context |
| 3 | Network connection | Records process-associated network activity |
| 13 | Registry value set | Records registry modifications that may support persistence or configuration changes |
| 22 | DNS query | Records process-level DNS lookup activity |

These events establish telemetry coverage. They do not represent confirmed malicious activity unless correlated with validated suspicious behaviour and detection logic.

## Wazuh Integration

The Wazuh agent is configured to collect:

```text
Microsoft-Windows-Sysmon/Operational
```

Sysmon events from `DESKTOP-QKT6LKD` are forwarded to the Wazuh platform, where they can be searched, correlated and evaluated by detection rules.

Telemetry visibility in Wazuh is treated as ingestion validation. A confirmed detection requires:

- Controlled activity
- Relevant Sysmon evidence
- A matching Wazuh rule or alert
- Analyst validation of the event context

## Detection Engineering Relevance

Sysmon telemetry supports investigation and detection use cases including:

- Suspicious PowerShell execution
- Process lineage analysis
- Command-line investigation
- Network service discovery
- Tool transfer
- Registry-based persistence
- DNS-based command-and-control activity
- Masquerading and unusual executable paths

## MITRE ATT&CK Coverage

| Technique | Telemetry relevance |
|---|---|
| `T1059.001 PowerShell` | Process creation and command-line context |
| `T1046 Network Service Discovery` | Process and network connection events |
| `T1105 Ingress Tool Transfer` | Process, network and file activity |
| `T1112 Modify Registry` | Registry value modification events |
| `T1071.004 DNS` | Process-level DNS query events |
| `T1036 Masquerading` | Image path, filename, parent process and hash context |

These mappings describe telemetry support and investigation capability. Confirmed detection claims are documented only after controlled activity and rule output are validated.

## Evidence

Raw installation and validation output is stored at:

```text
endpoint-telemetry/evidence/windows11-sysmon-installation.txt
```

Related Wazuh evidence and screenshots are stored in the detection-engineering and screenshots directories.

## Security Scope

All installation, telemetry generation and testing were performed inside the controlled, non-production lab.
