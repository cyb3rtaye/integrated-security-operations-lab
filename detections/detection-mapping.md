# Detection Mapping

## Purpose

This document maps validated lab activity to its telemetry source, Wazuh result and MITRE ATT&CK relevance.

**Activity → Telemetry → Wazuh processing → Analyst validation**

## Status Definitions

| Status | Meaning |
|---|---|
| Confirmed detection | A Wazuh rule generated an alert and the event context was validated |
| Telemetry validation | The expected event was collected, but no matching Wazuh alert was confirmed |
| Endpoint-protection validation | Microsoft Defender detected and remediated the safe test activity |

## Coverage Summary

| Scenario | Primary evidence | Wazuh result | MITRE ATT&CK | Status |
|---|---|---|---|---|
| Sysmon process telemetry | Sysmon Event ID `1` | Visible in Wazuh | Detection support | Telemetry validation |
| PowerShell script-block telemetry | PowerShell Event ID `4104` | Visible in Wazuh | `T1059.001 PowerShell` | Telemetry validation |
| Windows process auditing | Security Event ID `4688` | Visible in Wazuh | Detection support | Telemetry validation |
| Account discovery | `net user`, Sysmon Event ID `1` | Rule `92031` generated an alert | `T1087 Account Discovery` | Confirmed detection |
| Permission group discovery | `net localgroup Administrators`, Event ID `4688` | Visible in Wazuh | `T1069 Permission Groups Discovery` | Telemetry validation |
| Network service discovery | `Test-NetConnection`, PowerShell `4103`, Sysmon `3` | Present in Wazuh archives; rule `100110` did not trigger | `T1046 Network Service Discovery` | Telemetry validation |
| Failed logon activity | Security Event ID `4625` | Visible in Wazuh | `T1110 Brute Force` | Telemetry validation |
| Defender EICAR test | Defender Operational Event ID `1117` | Defender activity visible in Wazuh | Endpoint-protection use case | Endpoint-protection validation |
| PowerShell download and execution | PowerShell `4104`; supporting Sysmon events | Rule `92052` generated an alert | `T1059.001 PowerShell`, `T1105 Ingress Tool Transfer` | Confirmed detection |
| Kerberoasting-style TGS request | Security Event ID `4769` from `DC01` | Present in Wazuh archives; no alert confirmed | `T1558.003 Kerberoasting` | Telemetry validation |

## Confirmed Detections

### Account Discovery

The command below generated process telemetry and a Wazuh alert:

```powershell
net user
```

Validated fields included:

- Endpoint: `DESKTOP-QKT6LKD`
- Sysmon Event ID: `1`
- Process: `net1.exe`
- Wazuh rule: `92031`
- MITRE ATT&CK: `T1087`

### PowerShell Download and Execution

A benign script was hosted on Kali and executed from the Windows endpoint.

Validated evidence included:

- PowerShell Event ID `4104`
- Supporting Sysmon process and network telemetry
- Wazuh rule `92052`
- MITRE ATT&CK `T1059.001` and `T1105`

## Telemetry-Only Validations

### Network Service Discovery

```powershell
Test-NetConnection 192.168.56.40 -Port 443
```

PowerShell Event ID `4103` and Sysmon Event ID `3` were present in Wazuh archives. Custom rule `100110` did not trigger and remains under tuning.

### Failed Logon Activity

Three failed logon attempts against one account generated Security Event ID `4625` and were visible in Wazuh.

This validates failed logon telemetry under `T1110`. It does not validate password spraying because the test did not target multiple accounts.

### Kerberoasting-Style TGS Request

Security Event ID `4769` from `DC01` was present in Wazuh archives.

This validates the telemetry required to investigate `T1558.003`. No Wazuh alert was confirmed during the test.

## Evidence References

| Scenario | Documentation | Evidence |
|---|---|---|
| Account discovery | [`account-discovery-detection-validation.md`](../detection-engineering-wazuh/account-discovery-detection-validation.md) | [`account-discovery-wazuh-validation.txt`](../detection-engineering-wazuh/evidence/account-discovery-wazuh-validation.txt) |
| Group discovery | [`group-discovery-detection-validation.md`](../detection-engineering-wazuh/group-discovery-detection-validation.md) | [`group-discovery-wazuh-validation.txt`](../detection-engineering-wazuh/evidence/group-discovery-wazuh-validation.txt) |
| Network service discovery | [`network-service-discovery-validation.md`](../detection-engineering-wazuh/network-service-discovery-validation.md) | [`network-service-discovery-wazuh-validation.txt`](../detection-engineering-wazuh/evidence/network-service-discovery-wazuh-validation.txt) |
| Failed logons | [`password-spray-detection-validation.md`](../detection-engineering-wazuh/password-spray-detection-validation.md) | [`password-spray-wazuh-validation.txt`](../detection-engineering-wazuh/evidence/password-spray-wazuh-validation.txt) |
| Defender EICAR | [`defender-eicar-detection-validation.md`](../detection-engineering-wazuh/defender-eicar-detection-validation.md) | [`defender-eicar-wazuh-validation.txt`](../detection-engineering-wazuh/evidence/defender-eicar-wazuh-validation.txt) |
| Suspicious PowerShell | [`suspicious-powershell-download-execute-validation.md`](../detection-engineering-wazuh/suspicious-powershell-download-execute-validation.md) | [`suspicious-powershell-wazuh-validation.txt`](../detection-engineering-wazuh/suspicious-powershell-wazuh-validation.txt) |
| Kerberoasting-style TGS request | [`kerberoasting-tgs-request-validation.md`](../detection-engineering-wazuh/evidence/kerberoasting-tgs-request-validation.md) | [`kerberoasting-tgs-wazuh-validation.txt`](../detection-engineering-wazuh/evidence/kerberoasting-tgs-wazuh-validation.txt) |

## Rule Publication Status

- Rule `92031` and rule `92052` are documented through validated alerts.
- Custom rule `100110` remains under tuning and is not presented as production-ready.
- Sigma and custom Wazuh rule folders are retained for rules that are tested and documented later.

## Security Scope

All testing was performed inside the controlled, non-production lab.
