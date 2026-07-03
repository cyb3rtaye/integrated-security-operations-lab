# Network Design

## Purpose

This document defines the network architecture for the integrated security operations lab.

The design provides two separate communication paths:

- A host-only network for controlled communication between lab systems
- A NAT network for limited outbound internet access

This supports the wider security workflow:

**Attack simulation → Telemetry → Detection → Investigation → Response → Automation → Case management**

## Network Segments

| Network | Address Range | Function |
|---|---|---|
| Host-only network | `192.168.56.0/24` | Internal communication between enterprise, monitoring and attack-simulation systems |
| NAT network | `10.10.10.0/24` | Controlled outbound access for updates, package installation and external integrations |

The host-only network is the primary path for Active Directory, DNS, telemetry forwarding and controlled security testing.

The NAT network is not used as the primary path for domain services or internal security operations.

## Lab Systems

| System | Hostname | Host-only IP | NAT IP | Function |
|---|---|---:|---:|---|
| Windows Server 2025 | `DC01` | `192.168.56.30` | `10.10.10.4` | Active Directory Domain Services, DNS and AD CS |
| Windows 11 Enterprise | `DESKTOP-QKT6LKD` | `192.168.56.20` | `10.10.10.5` | Domain-joined monitored endpoint |
| Kali Linux | `kali` | `192.168.56.10` | `10.10.10.3` | Controlled adversary simulation |
| Ubuntu Server | `wazuh-server` | `192.168.56.40` | `10.10.10.6` | Wazuh manager, indexer and dashboard |

The Kali Linux terminal username is `cybert-attack`; the system hostname is `kali`.

## Domain and DNS Design

| Item | Value |
|---|---|
| Active Directory domain | `cyber-lab.local` |
| Domain Controller | `DC01` |
| Authoritative DNS server | `192.168.56.30` |
| Primary internal network | `192.168.56.0/24` |
| Internal name resolution | Active Directory-integrated DNS |

All domain-joined and security-monitoring systems use `DC01` for internal DNS resolution.

This supports:

- Kerberos authentication
- LDAP and LDAPS
- SMB access
- Group Policy processing
- Domain joins
- Service discovery
- Security-event correlation

Internal systems should use host-only addresses when communicating with Active Directory and monitoring services.

## Interface Design

Each virtual machine uses two network interfaces:

| Interface Type | Function |
|---|---|
| Host-only adapter | Internal lab communication and security testing |
| NAT adapter | Controlled outbound internet access |

The default gateway is provided through the NAT interface only.

The host-only interface provides access to the lab subnet and should not be used as an internet gateway.

## Internal Traffic Flow

```text
Kali Linux
192.168.56.10
        │
        │ Controlled attack simulation
        ▼
Windows 11 / DC01
192.168.56.20 / 192.168.56.30
        │
        │ Sysmon, Windows, PowerShell and Defender telemetry
        ▼
Wazuh Server
192.168.56.40
        │
        │ Alert review and investigation
        ▼
Analyst workflow
```

## Security Telemetry Flow

| Source | Destination | Purpose |
|---|---|---|
| Windows 11 | Wazuh server | Sysmon, Windows Security, System, Application and PowerShell events |
| DC01 | Wazuh server | Planned identity, authentication and Kerberos telemetry |
| Kali Linux | Windows systems | Controlled adversary activity |
| Wazuh server | Tines | Selected alert forwarding for enrichment and automation |
| Tines | Case-management process | Investigation and remediation handoff |

## Required Communication Paths

| Source | Destination | Service | Purpose |
|---|---|---|---|
| Windows 11 | DC01 | DNS, Kerberos, LDAP, SMB | Domain authentication and management |
| Kali Linux | DC01 and Windows 11 | Authorised test traffic | Controlled attack simulation |
| Windows 11 | Wazuh server | Wazuh agent communication | Security telemetry forwarding |
| Analyst workstation | Wazuh server | HTTPS | Dashboard access |
| Lab systems | Internet through NAT | HTTP/HTTPS and package services | Updates and approved external integrations |

Only services required for the documented workflows should be enabled.

## Network Validation

The following checks are used to confirm that the environment is operating correctly:

- Host-only IP configuration is present on every lab system
- `cyber-lab.local` resolves through `192.168.56.30`
- Windows 11 can locate and authenticate to `DC01`
- Kali Linux can resolve and reach authorised lab targets
- Windows 11 can reach the Wazuh server on the internal network
- Wazuh receives events from the monitored endpoint
- NAT connectivity provides outbound access without replacing the internal communication path

Validation evidence is stored in the repository's `evidence/` and `screenshots/` directories.

## Operational Controls

To reduce configuration drift and DNS failures:

- Host-only IP addresses remain static
- `DC01` remains the internal DNS authority
- Lab systems use `192.168.56.30` for domain DNS resolution
- The default gateway is assigned through the NAT interface only
- NAT interfaces are not treated as the primary domain communication path
- Network changes are validated with DNS, routing and connectivity checks
- Secrets and credentials are excluded from public evidence

## Security Boundaries

All attack simulation is restricted to systems inside the controlled lab environment.

The host-only network prevents direct exposure of internal lab services to the user's home network. NAT provides outbound connectivity without publishing lab services externally.

No production systems, third-party systems or unauthorised targets are included in the testing scope.

## Design Limitations

This is a virtualised lab architecture rather than a production network.

Current limitations include:

- No dedicated firewall appliance between lab segments
- No separate management VLAN
- No high-availability monitoring components
- No production-grade network access control
- Cloud and SaaS integrations remain dependent on controlled outbound NAT access

These limitations are documented to distinguish validated lab capability from production deployment.
