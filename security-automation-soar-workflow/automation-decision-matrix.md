# Automation Decision Matrix

| Scenario | Automated actions | Analyst review | Disruptive action |
|---|---|---|---|
| PowerShell download-and-execute | Parse alert, enrich internal source, create case payload, notify | Validate script, source and follow-on activity | Approval required |
| Defender EICAR detection | Confirm event and remediation status, create validation record | Confirm test context | Not required for validated EICAR test |
| Kerberos TGS request | Extract account, source, service and encryption fields; count related events | Determine whether activity is anomalous | Approval required |

## Escalation Criteria

Escalate when evidence shows an unknown source, malicious payload, repeated activity across systems, sensitive service-account targeting, failed remediation or follow-on compromise.

## Detection Gap Handling

When telemetry is present but no rule fires, the workflow records the event as telemetry validation and creates a detection-tuning task instead of claiming a confirmed detection.
