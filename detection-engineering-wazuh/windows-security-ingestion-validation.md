# Windows Security Event Ingestion Validation

## Purpose

This document confirms that Windows Security events from the Windows 11 endpoint are being ingested by Wazuh.

## Environment

| Item | Value |
|---|---|
| Endpoint | `DESKTOP-QKT6LKD` — `192.168.56.20` |
| Agent ID | `001` |
| Event channel | `Security` |

## Local Validation

```powershell
Get-WinEvent -LogName Security -MaxEvents 10
```

## Wazuh Validation

```text
agent.name: "DESKTOP-QKT6LKD" AND data.win.system.channel: "Security"
```

The event details confirmed the endpoint name, Security channel and event data.

## Result

Windows Security event ingestion and visibility were validated. No specific alert is claimed by this document.

## Evidence

- [Local Security event validation](evidence/windows11-security-local-validation.txt)
- [Wazuh log-source configuration](evidence/windows11-wazuh-log-source-configuration.txt)

## Security Scope

All validation activities were performed inside the controlled, non-production lab.
