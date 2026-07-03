# Jira-Ready Ticket Record: CASE-001

## Ticket Details

| Field | Value |
|---|---|
| Case ID | `CASE-001` |
| Summary | Suspicious PowerShell download-and-execute on `DESKTOP-QKT6LKD` |
| Status | Closed - Controlled validation |
| Severity | Medium |
| Integration status | Record prepared; not yet created in Jira |

## Detection Context

| Field | Value |
|---|---|
| Detection source | Wazuh |
| Rule ID | `92052` |
| Primary event | PowerShell Event ID `4104` |
| Supporting events | Sysmon Event IDs `1`, `3`, `11` |
| ATT&CK | `T1059.001`, `T1105` |
| Source | `192.168.56.10` |
| Endpoint | `DESKTOP-QKT6LKD` |

## Assessment

A benign script was hosted on Kali and downloaded and executed from the Windows endpoint. The behaviour matched a suspicious PowerShell pattern, but the source and script content were confirmed as expected lab activity.

## Evidence

- `../detection-engineering-wazuh/evidence/suspicious-powershell-local-validation.txt`
- `../detection-engineering-wazuh/evidence/suspicious-powershell-wazuh-validation.txt`
- `../screenshots/wazuh-detection/suspicious-powershell-local-validation.png`
- `../screenshots/wazuh-detection/suspicious-powershell-wazuh-validation.png`
- `../incident-investigation-response/case-001-suspicious-powershell-download-execute.md`

## Decision

| Field | Value |
|---|---|
| Malicious activity confirmed | No |
| Containment required | No |
| Escalation required | No |
| Outcome | Confirmed detection of expected test activity |
