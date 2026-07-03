# Lessons Learned

## Architecture and Integration

- Security tools provide more value when they are connected through a defined workflow.
- The project structure should reflect the operational sequence: telemetry, detection, investigation, response, automation and case management.
- Network, identity and DNS services must be stable before detection engineering can be trusted.

## Telemetry and Detection

- An active agent does not prove that useful telemetry is being collected.
- Local event generation should be validated before checking central ingestion.
- Telemetry visibility is not the same as a confirmed detection.
- A detection should only be marked as validated when the activity, event source, rule output and analyst review are all present.
- Sysmon, PowerShell and Windows Security logs provide complementary evidence and should be correlated.

## Detection Engineering

- Detection rules may require tuning even when the expected telemetry is present.
- Archive evidence remains useful when a custom rule does not trigger, but the result must be documented as telemetry validation.
- MITRE ATT&CK mappings must match the actual behaviour tested.
- Failed logons against one account should not be described as password spraying.

## Investigation and Response

- Investigation records should include the source system, user context, process or command, timestamps, rule details and supporting evidence.
- Response decisions should be based on validated context rather than alert severity alone.
- Safe simulations such as EICAR and benign PowerShell scripts can test workflows without using harmful payloads.

## Automation and Case Management

- Automation should be introduced after the detection and evidence flow is reliable.
- Tines workflows should preserve the original alert context and add enrichment without changing the evidence.
- Case-management records should link findings, ownership, actions and remediation status.

## Documentation

- File names, paths and status labels must remain consistent across the repository.
- Screenshots and command outputs should directly support the documented claim.
- Secrets, webhook URLs, tokens and credentials must be removed or redacted before publication.
- Completed, in-progress and planned work should be clearly separated.

## Security Scope

All testing was performed inside the controlled, non-production lab.
