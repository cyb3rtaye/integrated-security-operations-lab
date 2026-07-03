# Endpoint Protection

## Overview

Microsoft Defender Antivirus provides the endpoint protection layer for `DESKTOP-QKT6LKD`.

## Validated Capability

A safe EICAR test file was used to confirm:

- Defender real-time detection
- Defender remediation
- Defender Operational Event ID `1117`
- Forwarding of Defender telemetry to Wazuh
- Analyst review and documented closure

Detailed records:

- [Defender EICAR validation](../detection-engineering-wazuh/defender-eicar-detection-validation.md)
- [Incident case 002](../incident-investigation-response/case-002-defender-eicar-malware-detection.md)

The literal EICAR test string is not stored in public documentation.

## Security Scope

All endpoint protection validation was performed inside the controlled, non-production lab.
