# CASE-001: Suspicious PowerShell Download-and-Execute

## Summary

| Field | Value |
|---|---|
| Status | Closed - Controlled validation |
| Severity | Medium |
| Endpoint | `DESKTOP-QKT6LKD` |
| Source | `kali` / `192.168.56.10` |
| Detection source | Wazuh |
| Rule ID | `92052` |
| ATT&CK | `T1059.001 PowerShell`, `T1105 Ingress Tool Transfer` |

## Activity

A benign script named `t1059-demo.ps1` was hosted on Kali and downloaded and executed from the Windows endpoint.

## Evidence Chain

| Source | Evidence |
|---|---|
| PowerShell | Event ID `4104` captured script-block content |
| Sysmon | Event IDs `1`, `3`, `11` recorded process, network and file activity |
| Wazuh | Rule `92052` generated a suspicious PowerShell alert |

## Assessment

The behaviour matched a suspicious download-and-execute pattern. The source host and script content were confirmed as expected lab activity, and no malicious payload or follow-on compromise was identified.

## Response

- Reviewed PowerShell and Sysmon events
- Confirmed the source host and script content
- Confirmed no containment or escalation was required
- Closed as a validated detection of expected test activity

## Evidence

- `../detection-engineering-wazuh/evidence/suspicious-powershell-local-validation.txt`
- `../detection-engineering-wazuh/evidence/suspicious-powershell-wazuh-validation.txt`
- `../screenshots/wazuh-detection/suspicious-powershell-local-validation.png`
- `../screenshots/wazuh-detection/suspicious-powershell-wazuh-validation.png`

## Security Scope

All testing was performed inside the controlled, non-production lab.
