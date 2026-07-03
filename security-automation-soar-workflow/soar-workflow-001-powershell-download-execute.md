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
