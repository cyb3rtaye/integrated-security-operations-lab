# Network Configuration

## Purpose

This document records the network configuration used by the Active Directory enterprise lab.

The design separates internal lab communication from outbound internet access while preserving reliable domain, DNS and security-monitoring connectivity.

## Network Segments

| Network | Address Range | Function |
|---|---|---|
| Host-only network | `192.168.56.0/24` | Internal communication between the Domain Controller, Windows endpoint, Kali Linux and Wazuh server |
| NAT network | `10.10.10.0/24` | Controlled outbound internet access for updates, downloads and approved external integrations |

The host-only network is the primary path for domain services and internal security operations.

## System Addressing

| System | Hostname | Host-only IP | NAT IP | Role |
|---|---|---:|---:|---|
| Windows Server 2025 | `DC01` | `192.168.56.30` | `10.10.10.4` | Domain Controller, DNS and AD CS |
| Windows 11 Enterprise | `DESKTOP-QKT6LKD` | `192.168.56.20` | `10.10.10.5` | Domain-joined monitored endpoint |
| Kali Linux | `kali` | `192.168.56.10` | `10.10.10.3` | Controlled adversary simulation |
| Ubuntu Server | `wazuh-server` | `192.168.56.40` | `10.10.10.6` | Wazuh manager, indexer and dashboard |

## Interface Configuration

Each virtual machine uses two network adapters:

| Adapter | Function |
|---|---|
| Host-only adapter | Internal communication across `192.168.56.0/24` |
| NAT adapter | Outbound internet access through `10.10.10.0/24` |

The NAT adapter provides the default gateway.

The host-only adapter does not provide a default gateway and is reserved for internal lab communication.

## DNS Configuration

`DC01` at `192.168.56.30` is the authoritative DNS server for `cyber-lab.local`.

Internal systems use `192.168.56.30` as their DNS server to support:

- Domain Controller discovery
- Kerberos authentication
- LDAP and SMB access
- Group Policy processing
- Domain joins
- Internal service resolution

Approved DNS forwarders are used for external name resolution.

## Internal Communication Paths

| Source | Destination | Service or Purpose |
|---|---|---|
| Windows 11 | DC01 | DNS, Kerberos, LDAP, SMB and Group Policy |
| Kali Linux | DC01 and Windows 11 | Controlled and authorised security testing |
| Windows 11 | Wazuh server | Security telemetry forwarding |
| Analyst workstation | Wazuh server | HTTPS dashboard access |
| Lab systems | Internet through NAT | Updates, packages and approved external services |

## Validation

The network configuration is validated by confirming:

- Each system has the expected host-only IP address
- `cyber-lab.local` resolves through `192.168.56.30`
- `DC01.cyber-lab.local` resolves correctly
- Windows 11 can locate and authenticate to the Domain Controller
- Kali can resolve and reach authorised lab systems
- Windows 11 can reach the Wazuh server
- Wazuh receives telemetry from the Windows endpoint
- Outbound internet access works through the NAT interface

Supporting command output and screenshots are stored in the repository's `evidence/` and `screenshots/` directories.

## Operational Controls

To reduce network and DNS configuration drift:

- Host-only addresses remain static
- `DC01` remains the internal DNS authority
- The default gateway remains on the NAT interface only
- Internal domain communication uses the host-only network
- DNS forwarders are maintained on `DC01`
- Connectivity is revalidated after adapter or DNS changes
- Credentials and secrets are excluded from public documentation

## Security Scope

The host-only network restricts internal lab services to the virtual environment.

NAT provides outbound connectivity without directly publishing lab services to external networks.

All testing remains limited to the controlled, non-production lab.
