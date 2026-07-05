# Tines Live Workflow 001: PowerShell Alert Intake Validation

## Status

In progress.

## Validated Input

| Field | Value |
|---|---|
| Alert source | Wazuh-style PowerShell alert |
| Rule ID | `92052` |
| Description | PowerShell suspicious script block detected |
| ATT&CK | `T1059.001`, `T1105` |
| Endpoint | `DESKTOP-QKT6LKD` |

## Validation Result

Tines received the alert message and displayed the expected rule, endpoint and ATT&CK fields. The webhook URL is redacted and is not stored in the repository.

## Current Checkpoint

The workflow is paused after confirming the inbound event and selecting **Message only** in the relevant Tines view.

## Next Build Action

Extract the required fields and pass them into the decision and case-payload steps.

<!-- WORKFLOW-001-FINAL-VALIDATION -->

## Final Implementation and Validation Status

**Status:** Functionally complete and validated end to end
**Platform:** Tines
**Story:** `Workflow 001 - Suspicious PowerShell Download and Execute`
**Environment:** Controlled, non-production home security lab

### Completed workflow chain

1. Receive Wazuh PowerShell Alert
2. Extract Wazuh Alert Body
3. Validate Suspicious PowerShell Alert
4. Build Investigation Context
5. Check High-Severity Alert
6. Add MITRE ATT&CK Context
7. Build Analyst Review Summary
8. Generate Analyst Approval Link
9. Analyst Approval Form
10. Require Analyst Approval
11. Record Analyst Decision
12. Prepare Investigation Record

`Send Test Wazuh Alert` remains a separate HTTP Request test utility. It sends controlled JSON to the published webhook and is not connected to the main workflow with a canvas line.

### Validated alert values

- Rule ID: `92052`
- Rule level: `12`
- Description: `Suspicious PowerShell script block detected`
- Endpoint: `DESKTOP-QKT6LKD`
- Endpoint IP: `192.168.56.20`
- MITRE ATT&CK technique: `T1059.001`
- Technique name: `PowerShell`
- Tactic: `Execution`
- Safe test destination: `example.invalid`

### Human-in-the-loop approval

The analyst review page requires:

- A decision: `Approve`, `Reject`, or `Escalate`
- A written rationale

The final validation used `Approve`. The workflow successfully recorded:

- The selected decision
- Analyst rationale
- Authenticated analyst identity
- Page-submission timestamp

### Final investigation record

The final record contains:

- Alert timestamp and severity
- Wazuh rule information
- Endpoint name and IP address
- Observed PowerShell command
- MITRE ATT&CK context
- Analyst recommendation
- Analyst decision and rationale
- Analyst identity and decision timestamp
- Investigation status
- Containment status

The validated containment status was:

`No automatic containment performed`

### Sanitised export

The sanitised Tines story export is stored at:

`./tines-exports/workflow-001-suspicious-powershell-download-execute-sanitized.json`

The webhook secret was replaced with `REDACTED`. The private test-action webhook URL was replaced with an `example.invalid` placeholder.
