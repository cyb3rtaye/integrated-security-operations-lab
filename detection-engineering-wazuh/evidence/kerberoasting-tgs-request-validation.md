# Kerberos TGS Request Telemetry Validation

## Purpose

This document records collection of Domain Controller Kerberos service-ticket telemetry through Wazuh.

**Kerberos service-ticket request → DC01 Event ID 4769 → Wazuh archive visibility**

## Scenario

| Item | Value |
|---|---|
| Domain Controller | `DC01` — `192.168.56.30` |
| Source endpoint | `DESKTOP-QKT6LKD` — `192.168.56.20` |
| Domain | `cyber-lab.local` |
| Wazuh agent ID | `002` |
| Event ID | `4769` |
| MITRE ATT&CK relevance | `T1558.003 Kerberoasting` telemetry support |

## Validation

Local and Wazuh archive evidence confirmed:

- Event channel `Security`
- Event ID `4769`
- Computer `DC01.cyber-lab.local`
- Client address `192.168.56.20`
- Ticket encryption type `0x12`
- Service names including `DC01$` and `krbtgt`

## Detection Status

The event did not produce a Wazuh alert during validation.

Event ID `4769` is common Kerberos activity. The observed AES encryption type and service names do not by themselves prove Kerberoasting. This scenario therefore validates TGS telemetry readiness for future Kerberoasting detection, not a confirmed `T1558.003` detection.

## Evidence

- [Local DC01 validation](kerberoasting-tgs-local-validation.txt)
- [Wazuh archive validation](kerberoasting-tgs-wazuh-validation.txt)

## Security Scope

All testing was performed inside the controlled, non-production lab.
