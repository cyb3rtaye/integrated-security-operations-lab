# Incident Case Tracker

| Case ID | Scenario | Severity | Validation | Outcome |
|---|---|---|---|---|
| `CASE-001` | PowerShell download-and-execute | Medium | Wazuh rule `92052` validated | Closed - expected test activity |
| `CASE-002` | Defender EICAR detection | Low | Defender remediation and Wazuh ingestion validated | Closed - control validated |
| `CASE-003` | Kerberos TGS request | Informational | Wazuh archive telemetry validated; no alert | Closed - detection gap recorded |

## ATT&CK Coverage

| Case ID | Technique |
|---|---|
| `CASE-001` | `T1059.001`, `T1105` |
| `CASE-002` | Endpoint protection control validation |
| `CASE-003` | `T1558.003` telemetry relevance |

## Response Summary

No case required containment because all activity was authorised and controlled. Each case records the evidence reviewed, the validation level and the reason for closure.
