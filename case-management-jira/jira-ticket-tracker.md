# Jira-Ready Ticket Tracker

## Summary

| Case ID | Title | Severity | Status | Jira integration |
|---|---|---|---|---|
| `CASE-001` | PowerShell download-and-execute | Medium | Closed validation record | Not yet created |
| `CASE-002` | Defender EICAR detection | Low | Closed validation record | Not yet created |
| `CASE-003` | Kerberos TGS request | Informational | Closed telemetry record | Not yet created |

## Decision Summary

| Case ID | Detection status | Containment | Outcome |
|---|---|---|---|
| `CASE-001` | Wazuh rule `92052` validated | Not required | Expected controlled activity |
| `CASE-002` | Defender detection and remediation validated | Not required | Safe test file removed |
| `CASE-003` | Wazuh archive telemetry validated; no alert | Not required | Detection gap retained for tuning |
