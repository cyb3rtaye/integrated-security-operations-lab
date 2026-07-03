# Failed Logon Validation

## Purpose

This document records three controlled failed logon attempts against one lab account.

**Failed logon attempt → Windows Security Event ID 4625 → Evidence review**

## Scenario

| Item | Value |
|---|---|
| Endpoint | `DESKTOP-QKT6LKD` |
| Account tested | `CYBER-LAB\Administrator` |
| Activity | Three failed logon attempts |
| MITRE ATT&CK relevance | `T1110 Brute Force` |

## Test Activity

```powershell
runas /user:cyber-lab\administrator cmd
```

An intentionally incorrect password was entered for each attempt.

## Validation

Local Windows evidence confirmed three Event ID `4625` records.

The file named `password-spray-wazuh-validation.txt` contains the same local event listing and does not include Wazuh-specific fields. Wazuh ingestion must therefore be recaptured before it is claimed.

## Detection Status

This test does not validate `T1110.003 Password Spraying`, which requires attempts across multiple accounts using the same or a small number of passwords.

## Evidence

- [Local validation](evidence/password-spray-local-validation.txt)
- [Evidence gap note](evidence/password-spray-wazuh-validation.txt)

## Security Scope

All testing was performed inside the controlled, non-production lab.
