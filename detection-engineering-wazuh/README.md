# Detection Engineering with Wazuh

## Overview

This module documents the Wazuh detection layer used to centralise Windows telemetry, validate alerting and support incident investigation.

**Endpoint activity → Telemetry → Wazuh rule evaluation → Investigation → Response**

## Environment

| Component | Value |
|---|---|
| Wazuh server | `wazuh-server` — `192.168.56.40` |
| Windows endpoint | `DESKTOP-QKT6LKD` — `192.168.56.20` |
| Active Directory domain | `cyber-lab.local` |
| Windows endpoint agent | Active — agent ID `001` |
| Domain Controller agent | Active — agent ID `002` |

## Validated Capabilities

| Capability | Status |
|---|---|
| Wazuh manager, indexer and dashboard | Validated |
| Windows 11 agent connectivity | Validated |
| Sysmon ingestion | Validated |
| PowerShell ingestion | Validated |
| Windows Security event ingestion | Validated |
| Account discovery alert — rule `92031` | Validated |
| Permission group discovery | Telemetry validated; no alert claimed |
| Network service discovery | Telemetry validated; rule `100110` requires tuning |
| Failed logon activity | Local telemetry validated; Wazuh-specific evidence requires recapture |
| PowerShell download-and-execute | Endpoint and Wazuh event visibility validated; downstream alert handoff documented in the automation module |
| Microsoft Defender EICAR test | Defender detection, quarantine and Wazuh ingestion validated |
| Kerberos TGS request | Event ID `4769` ingestion validated; no Kerberoasting alert claimed |

## Documentation

| Document | Purpose |
|---|---|
| [Windows 11 Agent Deployment](windows11-agent-deployment.md) | Agent installation and connection validation |
| [Windows 11 Telemetry Validation](windows11-telemetry-validation.md) | General endpoint event visibility |
| [Sysmon Ingestion Validation](windows11-sysmon-ingestion-validation.md) | Sysmon event ingestion |
| [PowerShell Ingestion Validation](windows11-powershell-ingestion-validation.md) | PowerShell event ingestion |
| [Windows Security Ingestion Validation](windows-security-ingestion-validation.md) | Security log ingestion |
| [Account Discovery Validation](account-discovery-detection-validation.md) | Rule `92031` and `T1087` validation |
| [Permission Group Discovery Validation](group-discovery-detection-validation.md) | `T1069` telemetry validation |
| [Network Service Discovery Validation](network-service-discovery-validation.md) | `T1046` telemetry validation |
| [Failed Logon Validation](password-spray-detection-validation.md) | Event ID `4625` validation and evidence limitation |
| [Suspicious PowerShell Validation](suspicious-powershell-download-execute-validation.md) | PowerShell download-and-execute telemetry |
| [Defender EICAR Validation](defender-eicar-detection-validation.md) | Defender detection and Wazuh ingestion |
| [Custom Rule 100110 Notes](custom-rule-100110-tuning-notes.md) | Rule tuning outcome |
| [Kerberos TGS Request Validation](evidence/kerberoasting-tgs-request-validation.md) | Domain Controller Event ID `4769` validation |

## Validation Standard

A behaviour is described as a confirmed Wazuh detection only when the evidence includes the controlled activity, relevant telemetry and a matching Wazuh rule or alert. Archive or Discover visibility alone is recorded as telemetry validation.

## Evidence

Raw evidence is stored in [`evidence/`](evidence/).

## Security Scope

All detection testing was performed inside the controlled, non-production lab.
