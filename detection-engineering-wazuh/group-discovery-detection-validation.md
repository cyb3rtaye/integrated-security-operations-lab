# Permission Group Discovery Telemetry Validation

## Purpose

This document records validation of local administrator group discovery on the Windows 11 endpoint.

**`net localgroup Administrators` → Windows process telemetry → Wazuh visibility**

## Scenario

| Item | Value |
|---|---|
| Endpoint | `DESKTOP-QKT6LKD` |
| Domain | `cyber-lab.local` |
| Command | `net localgroup Administrators` |
| MITRE ATT&CK relevance | `T1069 Permission Groups Discovery` |

## Test Activity

```powershell
net localgroup Administrators
```

## Validation

The evidence confirmed:

- Windows Security Event ID `4688`
- Process image `net1.exe`
- Command line containing `localgroup Administrators`
- Event visibility in Wazuh

## Result

Permission group discovery telemetry was successfully collected by Wazuh. The available evidence does not show a matching Wazuh alert, so this is recorded as telemetry validation.

## Evidence

- [Local validation](evidence/group-discovery-local-validation.txt)
- [Wazuh validation](evidence/group-discovery-wazuh-validation.txt)

## Security Scope

All testing was performed inside the controlled, non-production lab.
