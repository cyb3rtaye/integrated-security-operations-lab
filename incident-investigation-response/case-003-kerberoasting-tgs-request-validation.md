# CASE-003: Kerberoasting-Style TGS Request Validation

## Summary

| Field | Value |
|---|---|
| Status | Closed - Telemetry validation |
| Severity | Informational |
| Domain Controller | `DC01` / `192.168.56.30` |
| Source endpoint | `DESKTOP-QKT6LKD` / `192.168.56.20` |
| Event ID | `4769` |
| ATT&CK relevance | `T1558.003 Kerberoasting` |

## Activity

A controlled Kerberos service-ticket request was generated. DC01 recorded Windows Security Event ID `4769`, and the event was collected in Wazuh archives.

## Validation

| Check | Result |
|---|---|
| DC01 Security event generated | Confirmed |
| Wazuh archive ingestion | Confirmed |
| Wazuh alert generated | Not observed |
| Ticket cracking performed | No |
| Credential theft observed | No |

## Assessment

Event ID `4769` is relevant to Kerberoasting investigations, but a normal service-ticket request is not sufficient to confirm Kerberoasting. This case validates Domain Controller telemetry and records a detection gap for future rule development.

## Response

No containment was required. Future detection logic should evaluate request volume, target service accounts, encryption type and source-host context.

## Evidence

- `../detection-engineering-wazuh/evidence/kerberoasting-tgs-local-validation.txt`
- `../detection-engineering-wazuh/evidence/kerberoasting-tgs-wazuh-validation.txt`
- `../screenshots/wazuh-detection/kerberoasting-tgs-local-validation.png`
- `../screenshots/wazuh-detection/kerberoasting-tgs-wazuh-validation.png`

## Security Scope

All testing was performed inside the controlled, non-production lab.
