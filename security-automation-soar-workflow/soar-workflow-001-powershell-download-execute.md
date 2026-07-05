# SOAR Workflow 001: Suspicious PowerShell Download-and-Execute

## Trigger

A Wazuh alert matching rule `92052` is received by Tines.

## Required Fields

- Rule ID and description
- Endpoint name and IP
- User context
- PowerShell Event ID `4104`
- Script or command content
- Source URL or IP
- ATT&CK technique values
- Timestamp

## Workflow

```text
Wazuh alert
    ↓
Validate required fields
    ↓
Classify source as internal or external
    ↓
Extract script, URL, process and endpoint context
    ↓
Apply severity and approval logic
    ↓
Prepare Jira-ready case payload and analyst notification
```

## Decision Logic

- Known internal source and benign test content: retain current severity and record validation
- Unknown source or unapproved script: escalate for investigation
- Malicious content or follow-on compromise: require analyst-approved containment

## Current Status

Live inbound alert validation is complete. Field extraction and downstream case creation remain in progress.

<!-- TINES-LIVE-IMPLEMENTATION-COMPLETE -->

## Live Tines Implementation

This investigation workflow has been implemented and validated as a live Tines story.

The workflow receives a controlled Wazuh-style suspicious PowerShell alert, validates rule `92052`, checks that the rule level is at least `12`, builds an investigation context, and enriches the alert with MITRE ATT&CK PowerShell execution information.

A Tines Page provides a human-in-the-loop review stage. An authenticated analyst must select `Approve`, `Reject`, or `Escalate` and provide a written rationale before the workflow continues.

The workflow records the analyst decision and creates a final structured investigation record. It does not automatically isolate or contain the endpoint.

Detailed validation is documented in:

[`tines-live-workflow-001-powershell-validation.md`](./tines-live-workflow-001-powershell-validation.md)

A sanitised story export is available at:

[`tines-exports/workflow-001-suspicious-powershell-download-execute-sanitized.json`](./tines-exports/workflow-001-suspicious-powershell-download-execute-sanitized.json)
