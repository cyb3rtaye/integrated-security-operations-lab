# Tines Implementation Plan

## Objective

Implement a live workflow that receives selected Wazuh alerts, extracts investigation fields, applies decision logic and prepares a Jira-ready case payload.

## Initial Workflow

The first live workflow uses the validated PowerShell alert:

| Field | Value |
|---|---|
| Wazuh rule | `92052` |
| Primary event | PowerShell Event ID `4104` |
| ATT&CK | `T1059.001`, `T1105` |
| Case mapping | `CASE-001` |

## Planned Tines Components

1. Webhook or event intake
2. Field extraction and validation
3. Internal-source contextualisation
4. Severity and decision logic
5. Analyst notification
6. Jira-ready case payload
7. Manual approval gate for disruptive actions

## Required Output

```json
{
  "case_id": "CASE-001",
  "rule_id": "92052",
  "endpoint": "DESKTOP-QKT6LKD",
  "severity": "medium",
  "decision": "analyst_review",
  "containment_approved": false
}
```

## Current Checkpoint

- Tines workspace is available
- A PowerShell alert message was received successfully
- Rule and ATT&CK fields were visible
- The current build is paused after confirming the inbound message and selecting **Message only**
- Webhook URLs and credentials are excluded from documentation

## Success Criteria

- Required fields are extracted reliably
- Internal and external indicators are handled differently
- Case payload is created without exposing secrets
- Analyst approval is required before disruptive action
- Workflow evidence is captured without publishing the webhook URL
