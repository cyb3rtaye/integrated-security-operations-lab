# Active Directory Lab Build Summary

## Purpose

This document summarises the build and validation of the Active Directory enterprise environment used by the integrated security operations lab.

The environment provides the identity, DNS, authentication and certificate-service foundation required for endpoint monitoring, detection engineering, controlled adversary simulation and incident investigation.

## Deployed Systems

| System | Hostname | Host-only IP | NAT IP | Function |
|---|---|---:|---:|---|
| Windows Server 2025 | `DC01` | `192.168.56.30` | `10.10.10.4` | Active Directory Domain Services, DNS and AD CS |
| Windows 11 Enterprise | `DESKTOP-QKT6LKD` | `192.168.56.20` | `10.10.10.5` | Domain-joined monitored endpoint |
| Kali Linux | `kali` | `192.168.56.10` | `10.10.10.3` | Controlled adversary simulation |
| Ubuntu Server | `wazuh-server` | `192.168.56.40` | `10.10.10.6` | Wazuh manager, indexer and dashboard |

## Implemented Services

The following services have been deployed and validated:

- Active Directory Domain Services
- Active Directory-integrated DNS
- Active Directory Certificate Services
- Kerberos authentication
- LDAP directory services
- Group Policy processing
- Windows 11 domain membership
- Internal host-only network communication
- Controlled outbound internet access through NAT
- Integration with the Wazuh monitoring environment

## Domain Configuration

| Item | Value |
|---|---|
| Domain | `cyber-lab.local` |
| Domain Controller | `DC01` |
| DNS Server | `192.168.56.30` |
| Primary internal subnet | `192.168.56.0/24` |
| Domain-joined workstation | `DESKTOP-QKT6LKD` |
| Attack-simulation host | `kali` |

`DC01` is the authoritative DNS server for the lab domain.

All domain-aware systems use `192.168.56.30` for internal name resolution.

## Build Sequence

The environment was built in the following order:

1. Windows Server was configured with static host-only addressing.
2. Active Directory Domain Services and DNS were installed.
3. The `cyber-lab.local` forest and domain were created.
4. `DC01` was promoted to Domain Controller.
5. Active Directory Certificate Services was added.
6. The Windows 11 endpoint was configured to use `DC01` for DNS.
7. The Windows 11 endpoint was joined to the domain.
8. Kali Linux was connected to the host-only network and configured for internal DNS resolution.
9. The Wazuh server was connected to the same internal network.
10. Connectivity, name resolution and domain membership were validated.

## Validation Performed

The following validation checks were completed:

- `DC01` hostname and domain configuration confirmed
- `cyber-lab.local` resolved through `192.168.56.30`
- `DC01.cyber-lab.local` resolved correctly
- Windows 11 domain membership confirmed
- Windows 11 logon server confirmed as `DC01`
- Windows 11 connectivity to the Domain Controller validated
- Kali DNS resolution through `DC01` validated
- Kali connectivity to authorised lab systems validated
- Wazuh server communication with the Windows endpoint validated
- NAT connectivity confirmed for controlled outbound access

## Security Operations Relevance

The Active Directory environment supports investigation and detection of:

- Successful and failed authentication
- Account and group discovery
- Kerberos service-ticket activity
- Service-account usage
- Privilege and role enumeration
- Domain authentication failures
- Suspicious administrative access
- Certificate-service activity
- Endpoint and identity correlation

This enables the wider workflow:

**Attack simulation → Identity telemetry → Detection → Investigation → Response → Automation → Case management**

## Evidence

Supporting evidence is stored in the repository's:

- `evidence/`
- `screenshots/`
- `detection-engineering-wazuh/`
- `incident-investigation-response/`

Evidence includes command output, DNS validation, domain membership checks, connectivity tests, Wazuh events and investigation records.

## Current Status

| Capability | Status |
|---|---|
| Domain Controller deployment | Completed |
| Active Directory domain | Completed |
| DNS configuration | Completed |
| Active Directory Certificate Services | Completed |
| Windows 11 domain join | Completed |
| Kali internal DNS integration | Completed |
| Host-only network validation | Completed |
| NAT outbound access | Completed |
| Wazuh integration | Completed baseline |
| Domain Controller telemetry expansion | In progress |

## Security Scope

All testing is restricted to the controlled, non-production lab.

No production identities, third-party systems or unauthorised targets are included.
