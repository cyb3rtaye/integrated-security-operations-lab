# Threat Intelligence Enrichment

## Overview

This folder documents indicator contextualisation used to support investigation decisions.

| Enrichment | Focus | Outcome |
|---|---|---|
| [ENRICH-001](enrichment-001-defender-eicar.md) | EICAR test artefact | Confirmed safe validation context |
| [ENRICH-002](enrichment-002-powershell-download-execute.md) | Internal URL, source IP and script | Confirmed internal expected activity |

Private RFC1918 addresses are assessed using internal asset context rather than public reputation services.

See [enrichment-tracker.md](enrichment-tracker.md) for the summary.

## Security Scope

All enrichment relates to controlled, non-production lab indicators.
