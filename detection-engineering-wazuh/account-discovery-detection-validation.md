# Account Discovery Detection Validation

## Purpose

This document records the validation of local account discovery on the Windows 11 endpoint.

**`net user` → Sysmon Event ID 1 → Wazuh rule `92031` → Analyst validation**

## Scenario

| Item | Value |
|---|---|
| Endpoint | `DESKTOP-QKT6LKD` |
| Domain | `cyber-lab.local` |
| Command | `net user` |
| Wazuh rule | `92031` — Discovery activity executed |
| MITRE ATT&CK | `T1087 Account Discovery` |

## Test Activity

```powershell
net user
```

## Validation

The evidence confirmed:

- Sysmon Event ID `1`
- Process image `net1.exe`
- Command line `net1 user`
- Wazuh rule ID `92031`
- MITRE ATT&CK mapping `T1087`

## Result

The account discovery activity triggered a Wazuh alert and was successfully validated.

## Evidence

- [Local validation](evidence/account-discovery-local-validation.txt)
- [Wazuh validation](evidence/account-discovery-wazuh-validation.txt)

## Security Scope

All testing was performed inside the controlled, non-production lab.
