# Tines Automation Implementation

## Purpose

This folder tracks the live Tines implementation for the security operations workflow.

## Current Status

- Tines workspace created
- Inbound PowerShell alert message received successfully
- Wazuh rule `92052` fields reviewed in Tines
- ATT&CK values `T1059.001` and `T1105` present in the test message
- Webhook URL excluded from documentation
- Workflow build paused after confirming the inbound message and selecting **Message only**

The detailed workflow design is stored in [security-automation-soar-workflow](../security-automation-soar-workflow/).

## Next Implementation Point

Continue the live PowerShell workflow by extracting required fields, applying decision logic and preparing a Jira-ready case payload.

## Security Scope

All automation testing uses controlled lab alerts and redacted integration details.
