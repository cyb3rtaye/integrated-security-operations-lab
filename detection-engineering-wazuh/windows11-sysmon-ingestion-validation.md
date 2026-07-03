# Windows 11 Sysmon Ingestion Validation

## Purpose

This document confirms that Sysmon telemetry from the Windows 11 endpoint is being ingested by Wazuh.

## Environment

| Item | Value |
|---|---|
| Endpoint | `DESKTOP-QKT6LKD` — `192.168.56.20` |
| Agent ID | `001` |
| Wazuh server | `wazuh-server` — `192.168.56.40` |
| Event channel | `Microsoft-Windows-Sysmon/Operational` |

## Local Validation

```powershell
Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -MaxEvents 10
```

Observed event IDs included `1`, `3`, `13` and `22`.

## Wazuh Validation

```text
agent.name: "DESKTOP-QKT6LKD" AND data.win.system.channel: "Microsoft-Windows-Sysmon/Operational"
```

The event details confirmed the endpoint name, Sysmon channel and event data.

## Result

Sysmon ingestion and event visibility were validated. No specific alert is claimed by this document.

## Evidence

- [Local Sysmon validation](evidence/windows11-sysmon-local-validation.txt)
- [Wazuh log-source configuration](evidence/windows11-wazuh-log-source-configuration.txt)

## Security Scope

All validation activities were performed inside the controlled, non-production lab.
