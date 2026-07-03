# ENRICH-001: Defender EICAR Indicator Review

## Context

| Field | Value |
|---|---|
| Related case | `CASE-002` |
| Indicator | `eicar-test-2.txt` |
| Source | Microsoft Defender |
| Event ID | `1117` |

## Assessment

EICAR is a safe antivirus test artefact used to validate detection and remediation. Defender detected and remediated the file, and Wazuh received the Defender event.

The literal EICAR test string is excluded from public documentation.

## Decision

| Field | Value |
|---|---|
| Malicious payload confirmed | No |
| Expected activity | Yes |
| Severity change | No |
| Containment required | No |
| Case support | Supports closure of `CASE-002` |
