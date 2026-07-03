# Windows 11 Wazuh Telemetry Validation

## Purpose

This document confirms that the Windows 11 endpoint is connected to Wazuh and forwarding security telemetry.

## Environment

| Item | Value |
|---|---|
| Endpoint | `DESKTOP-QKT6LKD` — `192.168.56.20` |
| Domain | `cyber-lab.local` |
| Agent ID | `001` |
| Agent status | Active |
| Wazuh server | `wazuh-server` — `192.168.56.40` |

## Validation

The following were confirmed:

- The endpoint appeared as active in Wazuh
- Recent events were visible
- Agent name and IP fields were present
- Windows process telemetry was available
- Security Configuration Assessment data was available

## Result

Central ingestion and general endpoint event visibility were validated. This does not by itself confirm a specific Wazuh detection.

Separate documents cover Sysmon, PowerShell and Windows Security ingestion.

## Evidence

Raw evidence is stored in [`evidence/`](evidence/).

## Security Scope

All validation activities were performed inside the controlled, non-production lab.
