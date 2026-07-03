# Integrated Security Operations Lab

## Overview

This repository documents an integrated security operations environment built in a controlled, non-production lab.

The project connects enterprise identity, endpoint telemetry, endpoint protection, detection engineering, investigation, enrichment, automation and case management into one workflow:

**Attack simulation → Telemetry → Detection → Investigation → Response → Automation → Case management**

## Lab Architecture

| System | Hostname | Host-only IP | Function |
|---|---|---:|---|
| Windows Server 2025 | `DC01` | `192.168.56.30` | Active Directory Domain Services, DNS and AD CS |
| Windows 11 Enterprise | `DESKTOP-QKT6LKD` | `192.168.56.20` | Domain-joined monitored endpoint |
| Kali Linux | `kali` | `192.168.56.10` | Controlled adversary simulation |
| Ubuntu Server | `wazuh-server` | `192.168.56.40` | Wazuh manager, indexer and dashboard |

The host-only network supports internal lab communication. NAT interfaces provide controlled outbound access.

## Implemented Capabilities

- Active Directory, DNS and domain-joined endpoint deployment
- Sysmon, PowerShell and Windows Security logging
- Microsoft Defender detection and remediation validation
- Wazuh deployment, endpoint integration and event ingestion
- ATT&CK-aligned detection and telemetry validation
- Structured incident investigation records
- Indicator enrichment and analyst decision support
- SOAR workflow design and live Tines intake validation
- Jira-ready case records

## Repository Navigation

| Area | Description |
|---|---|
| [Architecture](architecture/) | Architecture overview, network design and data flow |
| [Active Directory](active-directory-enterprise-lab/) | Identity, DNS and domain foundation |
| [Attack Simulation](attack-simulation/) | Controlled validation activity |
| [Endpoint Telemetry](endpoint-telemetry/) | Sysmon and Windows logging configuration |
| [Endpoint Protection](endpoint-protection/) | Microsoft Defender validation |
| [Wazuh Detection Engineering](detection-engineering-wazuh/) | Platform deployment, ingestion and validation |
| [Detections](detections/) | Detection mapping and rule documentation |
| [Incident Investigation](incident-investigation-response/) | Structured investigation cases |
| [Threat Intelligence](threat-intelligence-enrichment/) | Indicator contextualisation and enrichment |
| [SOAR Workflow Design](security-automation-soar-workflow/) | Automation logic and Tines implementation plan |
| [Tines Implementation](automation-tines/) | Live workflow status |
| [Case Management](case-management-jira/) | Jira-ready ticket records and tracker |
| [Evidence](evidence/) | Raw validation output |
| [Screenshots](screenshots/) | Visual evidence |

## Project Status

| Capability | Status |
|---|---|
| Architecture and Active Directory | Completed |
| Endpoint telemetry baseline | Completed |
| Microsoft Defender baseline | Completed |
| Wazuh deployment and endpoint integration | Completed |
| Detection and investigation cases | Completed and expanding |
| Threat-intelligence enrichment baseline | Completed |
| SOAR workflow documentation | Completed |
| Live Tines workflow | In progress |
| Jira-ready case records | Completed |
| Live Jira integration | Planned |
| AWS cloud security | Planned |
| Forensic investigation | Planned |
| DevSecOps container security | Planned |
| Agentic AI security | Planned |

## Evidence Standard

Claims are supported by command output, configuration records, event data, alerts, screenshots and analyst notes. Telemetry visibility is not described as a confirmed detection unless the activity, event source and detection rule have been validated.

## Security Scope

All testing is restricted to the controlled, non-production lab.

Credentials, API keys, webhook URLs and other secrets are excluded or redacted.
