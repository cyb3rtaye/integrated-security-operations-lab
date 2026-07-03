# Microsoft Defender EICAR Detection Validation

## Purpose

This document records Microsoft Defender detection and remediation of the safe EICAR antivirus test file, followed by Wazuh ingestion of the Defender event.

**EICAR test file → Defender detection and quarantine → Event ID 1117 → Wazuh visibility**

## Scenario

| Item | Value |
|---|---|
| Endpoint | `DESKTOP-QKT6LKD` |
| Defender channel | `Microsoft-Windows-Windows Defender/Operational` |
| Event ID | `1117` |
| Threat name | `Virus:DOS/EICAR_Test_File` |
| Action | Quarantine |

## Test Activity

The official EICAR test string was written to a test file on the Windows 11 endpoint. The signature is not reproduced in this public document to avoid antivirus scanning of the repository content.

## Validation

The evidence confirmed:

- Microsoft Defender detected the EICAR test file
- Real-time protection applied quarantine
- Action status reported no additional action required
- Defender Event ID `1117` was ingested into Wazuh

## Result

Microsoft Defender detection, remediation and central event ingestion were successfully validated.

## Evidence

- [Local Defender validation](evidence/defender-eicar-local-validation.txt)
- [Wazuh ingestion validation](evidence/defender-eicar-wazuh-validation.txt)

## Security Scope

All testing was performed inside the controlled, non-production lab.
