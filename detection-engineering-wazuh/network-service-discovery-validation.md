# Network Service Discovery Telemetry Validation

## Purpose

This document records validation of a controlled service-reachability check from the Windows 11 endpoint.

**`Test-NetConnection` → PowerShell and Sysmon telemetry → Wazuh archive visibility**

## Scenario

| Item | Value |
|---|---|
| Endpoint | `DESKTOP-QKT6LKD` |
| Target | `192.168.56.40:443` |
| Command | `Test-NetConnection 192.168.56.40 -Port 443` |
| MITRE ATT&CK relevance | `T1046 Network Service Discovery` |

## Test Activity

```powershell
Test-NetConnection 192.168.56.40 -Port 443
```

## Validation

PowerShell evidence confirmed Event ID `4103` and the `Test-NetConnection` command.

Sysmon evidence confirmed Event ID `3`, the destination `192.168.56.40:443` and `powershell.exe` as the initiating process.

## Detection Status

Wazuh archives contained the expected telemetry. Custom rule `100110` did not trigger, so this scenario is recorded as telemetry validation rather than an alert-based detection.

## Evidence

- [Local validation](evidence/network-service-discovery-local-validation.txt)
- [Wazuh validation](evidence/network-service-discovery-wazuh-validation.txt)
- [Rule 100110 tuning notes](custom-rule-100110-tuning-notes.md)

## Security Scope

All testing was performed inside the controlled, non-production lab.
