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
