# Controlled Attack Simulation

## Purpose

This folder records the controlled activity used to validate telemetry, detections and investigation workflows.

## Completed Scenarios

| Scenario | Primary evidence | Status |
|---|---|---|
| Account discovery | Process telemetry and Wazuh validation | Completed |
| Permission group discovery | Process telemetry and Wazuh validation | Completed |
| Network service discovery | PowerShell and Sysmon telemetry | Telemetry validated |
| Failed logon activity | Windows Security Event ID `4625` | Telemetry validated |
| PowerShell download-and-execute | PowerShell Event ID `4104` and Wazuh rule `92052` | Detection validated |
| Defender EICAR test | Defender Event ID `1117` | Control validated |
| Kerberos TGS request | DC01 Security Event ID `4769` | Telemetry validated |

Detailed validation records are stored in [detection-engineering-wazuh](../detection-engineering-wazuh/) and [incident-investigation-response](../incident-investigation-response/).

## Security Scope

All activity is restricted to the controlled, non-production lab.
