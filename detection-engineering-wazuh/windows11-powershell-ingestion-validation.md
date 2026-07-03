# Windows 11 PowerShell Ingestion Validation

## Purpose

This document confirms that PowerShell telemetry from the Windows 11 endpoint is being ingested by Wazuh.

## Environment

| Item | Value |
|---|---|
| Endpoint | `DESKTOP-QKT6LKD` — `192.168.56.20` |
| Agent ID | `001` |
| Event channel | `Microsoft-Windows-PowerShell/Operational` |

## Local Validation

```powershell
Get-WinEvent -LogName "Microsoft-Windows-PowerShell/Operational" -MaxEvents 10
```

Event ID `4104` provides PowerShell script block content.

## Wazuh Validation

```text
agent.name: "DESKTOP-QKT6LKD" AND data.win.system.channel: "Microsoft-Windows-PowerShell/Operational"
```

The event details confirmed the endpoint name, PowerShell channel and event data.

## Result

PowerShell ingestion and event visibility were validated. No specific alert is claimed by this document.

## Evidence

- [Local PowerShell validation](evidence/windows11-powershell-local-validation.txt)
- [Wazuh log-source configuration](evidence/windows11-wazuh-log-source-configuration.txt)

## Security Scope

All validation activities were performed inside the controlled, non-production lab.
