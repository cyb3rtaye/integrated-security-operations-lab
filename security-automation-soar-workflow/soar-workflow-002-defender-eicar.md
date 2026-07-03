# SOAR Workflow 002: Microsoft Defender EICAR Validation

## Trigger

A Defender Operational event with Event ID `1117` is received through Wazuh.

## Workflow

1. Confirm the endpoint and detection timestamp.
2. Confirm that the file is the authorised EICAR test artefact.
3. Confirm Defender remediation status.
4. Record Wazuh visibility.
5. Create or update a validation case.
6. Close automatically only when the test context and remediation are confirmed.

## Escalation

Escalate when the file is not the approved test artefact, remediation failed, the same detection appears on other endpoints or follow-on activity is present.

## Response Boundary

The workflow does not isolate the endpoint automatically.
