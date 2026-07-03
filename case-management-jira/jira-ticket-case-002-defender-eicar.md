# Jira-Ready Ticket Record: CASE-002

## Ticket Details

| Field | Value |
|---|---|
| Case ID | `CASE-002` |
| Summary | Microsoft Defender EICAR detection on `DESKTOP-QKT6LKD` |
| Status | Closed - Controlled validation |
| Severity | Low |
| Integration status | Record prepared; not yet created in Jira |

## Detection Context

| Field | Value |
|---|---|
| Detection source | Microsoft Defender |
| Central visibility | Wazuh |
| Event ID | `1117` |
| Log source | `Microsoft-Windows-Windows Defender/Operational` |
| Endpoint | `DESKTOP-QKT6LKD` |

## Assessment

Microsoft Defender detected and remediated the safe EICAR test file. The Defender event was forwarded to Wazuh and reviewed centrally.

## Evidence

- `../detection-engineering-wazuh/evidence/defender-eicar-local-validation.txt`
- `../detection-engineering-wazuh/evidence/defender-eicar-wazuh-validation.txt`
- `../screenshots/wazuh-detection/defender-eicar-local-validation.png`
- `../screenshots/wazuh-detection/defender-eicar-wazuh-validation.png`
- `../incident-investigation-response/case-002-defender-eicar-malware-detection.md`

## Decision

| Field | Value |
|---|---|
| Remediation confirmed | Yes |
| Malicious activity confirmed | No; safe test file |
| Containment required | No |
| Escalation required | No |
| Outcome | Endpoint protection control validated |
