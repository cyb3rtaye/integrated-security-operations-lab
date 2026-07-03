# Jira-Ready Ticket Record: CASE-003

## Ticket Details

| Field | Value |
|---|---|
| Case ID | `CASE-003` |
| Summary | Kerberos TGS request validation on `DC01` |
| Status | Closed - Telemetry validation |
| Severity | Informational |
| Integration status | Record prepared; not yet created in Jira |

## Event Context

| Field | Value |
|---|---|
| Source endpoint | `DESKTOP-QKT6LKD` / `192.168.56.20` |
| Domain Controller | `DC01` / `192.168.56.30` |
| Event ID | `4769` |
| Log source | Windows Security |
| ATT&CK relevance | `T1558.003 Kerberoasting` |
| Wazuh alert | Not observed |
| Wazuh archive evidence | Confirmed |

## Assessment

The test generated a Kerberos service-ticket request and confirmed that DC01 Event ID `4769` reached Wazuh archives. No ticket cracking, credential theft or validated Kerberoasting alert occurred.

## Evidence

- `../detection-engineering-wazuh/evidence/kerberoasting-tgs-local-validation.txt`
- `../detection-engineering-wazuh/evidence/kerberoasting-tgs-wazuh-validation.txt`
- `../screenshots/wazuh-detection/kerberoasting-tgs-local-validation.png`
- `../screenshots/wazuh-detection/kerberoasting-tgs-wazuh-validation.png`
- `../incident-investigation-response/case-003-kerberoasting-tgs-request-validation.md`

## Decision

| Field | Value |
|---|---|
| Detection confirmed | No |
| Telemetry confirmed | Yes |
| Containment required | No |
| Escalation required | No |
| Outcome | Kerberos telemetry baseline validated |
