# Windows 11 Wazuh Agent Deployment

## Purpose

This document records deployment and validation of the Wazuh agent on the Windows 11 endpoint.

**Windows telemetry → Wazuh agent → Wazuh manager**

## Environment

| Item | Value |
|---|---|
| Endpoint | `DESKTOP-QKT6LKD` — `192.168.56.20` |
| Domain | `cyber-lab.local` |
| Wazuh server | `wazuh-server` — `192.168.56.40` |
| Wazuh version | `4.14.5` |
| Agent communication | `1514/tcp` |
| Agent enrolment | `1515/tcp` |

## Installation

```powershell
Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.14.5-1.msi -OutFile "$env:TEMP\wazuh-agent.msi"
msiexec.exe /i "$env:TEMP\wazuh-agent.msi" /q WAZUH_MANAGER="192.168.56.40"
Start-Service WazuhSvc
```

## Validation

The deployment was confirmed through:

- `WazuhSvc` running on Windows 11
- Connectivity to `192.168.56.40:1514`
- Server-side status showing `DESKTOP-QKT6LKD` as active
- Endpoint events visible in Wazuh

## Collected Channels

- Application
- Security
- System
- `Microsoft-Windows-Sysmon/Operational`
- `Microsoft-Windows-PowerShell/Operational`

## Evidence

- [Agent installation](evidence/windows11-wazuh-agent-installation.txt)
- [Agent control list](evidence/wazuh-agent-control-list.txt)
- [Log-source configuration](evidence/windows11-wazuh-log-source-configuration.txt)

## Security Scope

All deployment and validation activities were performed inside the controlled, non-production lab.
