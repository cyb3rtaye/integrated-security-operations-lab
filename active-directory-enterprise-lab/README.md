# Active Directory Enterprise Lab

## Overview

This module documents the enterprise identity foundation used by the integrated security operations lab.

The environment provides the domain, authentication, DNS and certificate services required for endpoint monitoring, adversary simulation, detection engineering and incident investigation.

## Environment

| Component | Value |
|---|---|
| Domain | `cyber-lab.local` |
| Domain Controller | `DC01` |
| Domain Controller IP | `192.168.56.30` |
| DNS Server | `192.168.56.30` |
| Domain-joined endpoint | `DESKTOP-QKT6LKD` |
| Endpoint IP | `192.168.56.20` |
| Attack-simulation system | `kali` |
| Kali IP | `192.168.56.10` |

## Implemented Capabilities

- Active Directory Domain Services deployment
- Active Directory-integrated DNS
- Active Directory Certificate Services
- Windows 11 domain enrolment
- Domain authentication and name-resolution validation
- Kerberos, LDAP, LDAPS and SMB service availability
- Internal host-only network communication
- Controlled integration with attack-simulation and monitoring systems

## Role in the Security Operations Architecture

This environment provides the identity and authentication telemetry required for:

- Account and group discovery investigations
- Failed logon and password-spraying detection
- Kerberos service-ticket monitoring
- Domain account and privilege analysis
- Endpoint and identity correlation
- Incident investigation and response

The Active Directory environment is connected to the wider workflow:

**Attack simulation → Identity telemetry → Wazuh detection → Investigation → Response → Automation → Case management**

## Documentation

| File | Description |
|---|---|
| [Lab Build Summary](lab-build-summary.md) | Build decisions, deployed services and validation results |
| [Domain Configuration](domain-configuration.md) | Domain, DNS, authentication and certificate-service configuration |
| [Network Configuration](network-configuration.md) | Host-only and NAT adapter design and connectivity validation |

## Validation

The environment has been validated through:

- Domain discovery
- DNS resolution through `DC01`
- Windows 11 domain membership
- Domain Controller connectivity
- Kerberos and LDAP service availability
- Kali access to authorised lab services
- Internal network communication across `192.168.56.0/24`

Supporting evidence is stored in the repository's central `evidence/` and `screenshots/` directories.

## Security Scope

All testing is restricted to the controlled, non-production lab.
