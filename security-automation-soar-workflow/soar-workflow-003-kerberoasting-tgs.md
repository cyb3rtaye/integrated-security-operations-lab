# SOAR Workflow 003: Kerberos TGS Request Investigation

## Trigger

A DC01 Windows Security Event ID `4769` is received after matching future Kerberos detection logic.

## Required Fields

- Requesting account
- Source IP and host
- Target service or SPN
- Ticket encryption type
- Event count and time window
- Related account or group discovery activity

## Workflow

```text
Event 4769
    ↓
Extract account, source, service and encryption context
    ↓
Compare activity with baseline and recent events
    ↓
Identify sensitive or unusual service-account targeting
    ↓
Create investigation record or tuning task
    ↓
Require analyst approval before account or endpoint action
```

## Current Validation Level

Event ID `4769` reached Wazuh archives, but no Wazuh alert was observed. This workflow remains a design until detection logic is validated.

## Response Boundary

The workflow does not disable accounts, reset passwords or isolate systems automatically.
