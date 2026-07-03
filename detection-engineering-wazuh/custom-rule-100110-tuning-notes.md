# Custom Wazuh Rule 100110 Tuning Notes

## Purpose

This document records the outcome of custom rule `100110`, created to detect PowerShell `Test-NetConnection` activity.

## Rule Objective

| Item | Value |
|---|---|
| Rule ID | `100110` |
| Intended behaviour | Detect `Test-NetConnection` usage |
| MITRE ATT&CK relevance | `T1046 Network Service Discovery` |
| Endpoint | `DESKTOP-QKT6LKD` |

## Test Activity

```powershell
Test-NetConnection 192.168.56.40 -Port 443
```

## Observed Telemetry

Wazuh archives contained:

- PowerShell Event ID `4103`
- Sysmon Event ID `3`
- Destination `192.168.56.40:443`
- Process `powershell.exe`

## Result

Rule `100110` did not trigger. The underlying telemetry was available, but the rule logic did not match the decoded fields.

## Required Tuning

1. Confirm the exact decoded field containing `Test-NetConnection`.
2. Test the revised rule with `wazuh-logtest`.
3. Validate the ruleset before restarting the manager.
4. Replay the controlled command and confirm an alert before marking the rule as validated.

## Status

Tuning required. No confirmed alert is claimed.

## Evidence

- [Network service discovery evidence](evidence/network-service-discovery-wazuh-validation.txt)

## Security Scope

All testing was performed inside the controlled, non-production lab.
