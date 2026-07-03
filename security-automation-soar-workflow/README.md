# Security Automation and Response Workflows

## Overview

This folder documents automation logic for three validated security scenarios and the live Tines implementation plan.

| Workflow | Scenario | Current status |
|---|---|---|
| [001](soar-workflow-001-powershell-download-execute.md) | PowerShell download-and-execute | Live intake validated; workflow in progress |
| [002](soar-workflow-002-defender-eicar.md) | Defender EICAR detection | Design complete |
| [003](soar-workflow-003-kerberoasting-tgs.md) | Kerberos TGS request | Design complete; alert logic pending |

Supporting documents:

- [Automation decision matrix](automation-decision-matrix.md)
- [Tines implementation plan](tines-implementation-plan.md)
- [Live PowerShell workflow validation](tines-live-workflow-001-powershell-validation.md)

## Design Principle

Automation may enrich, notify and prepare case records. Endpoint isolation, account disablement and other disruptive actions require analyst approval.

## Security Scope

All workflow testing uses controlled lab alerts and redacted integration details.
