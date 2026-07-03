# Domain Configuration

## Purpose

This document records the Active Directory domain configuration used by the integrated security operations lab.

The domain provides the identity, authentication, DNS and certificate-service foundation required for endpoint monitoring, attack simulation, detection engineering and incident investigation.

## Domain Details

| Item | Value |
|---|---|
| Domain name | `cyber-lab.local` |
| Domain Controller | `DC01` |
| Domain Controller IP | `192.168.56.30` |
| DNS server | `192.168.56.30` |
| Domain-joined workstation | `DESKTOP-QKT6LKD` |
| Workstation IP | `192.168.56.20` |
| Attack-simulation system | `kali` |
| Kali IP | `192.168.56.10` |

## Active Directory Services

The Domain Controller provides:

- Active Directory Domain Services
- Active Directory-integrated DNS
- Kerberos authentication
- LDAP directory services
- Group Policy processing
- Active Directory Certificate Services
- Domain account and computer management

## DNS Configuration

`DC01` is the authoritative DNS server for the `cyber-lab.local` domain.

All domain-aware systems use `192.168.56.30` for internal name resolution.

This supports:

- Domain Controller discovery
- Kerberos service location
- LDAP and SMB access
- Group Policy processing
- Domain joins
- Internal service resolution

External DNS queries are forwarded through approved DNS forwarders while internal domain resolution remains authoritative on `DC01`.

## Domain Membership

The Windows 11 workstation `DESKTOP-QKT6LKD` is joined to `cyber-lab.local`.

The workstation has been validated through:

- Domain membership checks
- Domain Controller discovery
- Logon server validation
- DNS resolution through `DC01`
- Connectivity to domain services
- Successful internal communication over the host-only network

## Authentication and Directory Services

The domain supports the following security-relevant activity:

| Service | Security Relevance |
|---|---|
| Kerberos | Authentication, service-ticket monitoring and Kerberoasting detection |
| LDAP | Directory queries, account discovery and group enumeration |
| SMB | Domain resource access and remote administration activity |
| Group Policy | Centralised configuration and security-control deployment |
| AD CS | Certificate services and certificate-based authentication scenarios |

## Security Telemetry Relevance

The domain environment supports detection and investigation of:

- Failed and successful logons
- Account discovery
- Group and privilege discovery
- Kerberos service-ticket requests
- Service-account activity
- Domain authentication failures
- Suspicious administrative access
- Certificate-service activity

Relevant telemetry is collected from Windows Security logs and forwarded to the central Wazuh platform where configured.

## Validation

The following checks confirm the domain is operational:

- `cyber-lab.local` resolves through `192.168.56.30`
- `DC01.cyber-lab.local` resolves correctly
- `DESKTOP-QKT6LKD` identifies `cyber-lab.local` as its domain
- The workstation identifies `DC01` as its logon server
- Kali can resolve and reach authorised domain services
- DNS and authentication traffic use the host-only lab network

Supporting evidence is stored in the repository's `evidence/` and `screenshots/` directories.

## Security Scope

All domain testing is restricted to the controlled, non-production lab.

No production identities, credentials or external systems are included.
