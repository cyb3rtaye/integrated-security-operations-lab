# Architecture Overview

## Purpose

This project implements an integrated security operations architecture in a controlled, non-production environment.

The architecture demonstrates how enterprise identity, endpoint telemetry, endpoint protection, detection engineering, incident investigation, automation, threat intelligence and case management operate as one connected security workflow.

**Attack simulation → Telemetry → Detection → Investigation → Response → Automation → Case management**

## Current Lab Topology

| System | Hostname | IP Address | Function |
|---|---|---:|---|
| Windows Server 2025 | DC01 | 192.168.56.30 | Active Directory Domain Services, DNS and AD CS |
| Windows 11 Enterprise | DESKTOP-QKT6LKD | 192.168.56.20 | Domain-joined monitored endpoint |
| Kali Linux | kali | 192.168.56.10 | Controlled adversary simulation |
| Ubuntu Server | wazuh-server | 192.168.56.40 | Wazuh manager, indexer and dashboard |

The environment uses a host-only network for internal communication and NAT interfaces for controlled outbound internet access.

## Architecture Layers

| Layer | Technologies | Function |
|---|---|---|
| Enterprise identity | Active Directory, DNS, AD CS | Identity, authentication and certificate services |
| Endpoint systems | Windows Server, Windows 11 | Enterprise workloads and security telemetry sources |
| Attack simulation | Kali Linux, Impacket and controlled tooling | Generates authorised adversary activity |
| Endpoint telemetry | Sysmon, Windows Security logs and PowerShell logging | Captures process, network, registry and script activity |
| Endpoint protection | Microsoft Defender Antivirus | Prevention, behavioural monitoring and remediation evidence |
| Detection engineering | Wazuh | Centralised ingestion, correlation, rule evaluation and alerting |
| Threat intelligence | Indicator enrichment and reputation analysis | Adds context to suspicious infrastructure and observables |
| Incident investigation | Wazuh, Windows events and analyst evidence | Supports triage, validation and investigation decisions |
| Automation | Tines | Alert ingestion, enrichment, notification and response orchestration |
| Case management | Jira | Tracks investigation findings, ownership and remediation |
| Forensics | Velociraptor and Volatility | Planned endpoint collection and memory analysis |
| Cloud security | AWS IAM, S3, CloudTrail and GuardDuty | Planned cloud monitoring and investigation |
| DevSecOps | Docker and Trivy | Planned container vulnerability and build-security validation |
| Agentic AI security | Prompt-injection testing and monitoring controls | Planned AI security testing and defensive validation |

## Implementation Status

| Capability | Status |
|---|---|
| Active Directory, DNS and AD CS | Completed |
| Windows 11 domain integration | Completed |
| Internal network validation | Completed |
| Sysmon and Windows logging | Completed |
| Wazuh platform deployment | Completed |
| Windows endpoint integration | Completed |
| Endpoint telemetry ingestion | Completed |
| Detection and investigation cases | Completed and expanding |
| Microsoft Defender validation | Completed baseline |
| Threat-intelligence enrichment | In progress |
| Tines automation integration | In progress |
| Jira case-management integration | In progress |
| AWS cloud security | Planned |
| Forensic investigation | Planned |
| DevSecOps container security | Planned |
| Agentic AI security | Planned |

## Core Design Principles

### Integration over isolation

Every capability must support the wider security operations workflow. Tools are not implemented as disconnected demonstrations.

### Evidence-backed validation

Technical claims are supported by command output, configuration records, event data, alerts, screenshots and investigation notes.

### Detection accuracy

Telemetry visibility is not described as a confirmed detection unless the activity, event source and detection rule have been validated.

### Controlled testing

All adversary simulation is restricted to the authorised lab environment.

## End-to-End Workflow

```text
1. Controlled activity is generated from Kali Linux or a Windows endpoint
        ↓
2. Active Directory, Windows, Sysmon, PowerShell or Defender generates telemetry
        ↓
3. The Wazuh agent forwards security events to the Wazuh platform
        ↓
4. Wazuh decoders and rules evaluate the activity
        ↓
5. Alerts and supporting telemetry are reviewed
        ↓
6. The analyst validates scope, context and potential impact
        ↓
7. Response actions are performed manually or through Tines
        ↓
8. Investigation findings and remediation actions are recorded
        ↓
9. Detection logic and documentation are improved
