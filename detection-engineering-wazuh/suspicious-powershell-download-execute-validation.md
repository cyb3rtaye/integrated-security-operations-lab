# Suspicious PowerShell Download-and-Execute Validation

## Purpose

This document records a benign PowerShell download-and-execute scenario.

**Kali-hosted script → PowerShell execution → Event ID 4104 and Sysmon telemetry → Wazuh visibility**

## Scenario

| Item | Value |
|---|---|
| Endpoint | `DESKTOP-QKT6LKD` |
| Script host | `kali` — `192.168.56.10` |
| Script | `t1059-demo.ps1` |
| MITRE ATT&CK relevance | `T1059.001 PowerShell`, `T1105 Ingress Tool Transfer` |

## Test Activity

The hosted script contained benign discovery commands only:

```powershell
Write-Output "Benign PowerShell download-and-execute validation"
whoami
hostname
Get-Date
Get-Process | Select-Object -First 5
Get-LocalUser | Select-Object -First 5
```

## Validation

The evidence confirmed:

- PowerShell Script Block Logging Event ID `4104`
- Supporting Sysmon process, network and file telemetry
- Event visibility in Wazuh

Rule `92052` was observed during the downstream Tines alert-handoff test, but the rule fields are not reproduced in this folder's evidence file.

## Result

The scenario validates endpoint telemetry and Wazuh event visibility. The downstream automation module contains the alert-handoff evidence.

## Evidence

- [Local validation](evidence/suspicious-powershell-local-validation.txt)
- [Wazuh event validation](suspicious-powershell-wazuh-validation.txt)

## Security Scope

All testing was performed inside the controlled, non-production lab.
