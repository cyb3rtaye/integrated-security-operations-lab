# Sanitised Tines Story Exports

This directory contains sanitised Tines story exports for review and reproduction.

## Workflow 001

`workflow-001-suspicious-powershell-download-execute-sanitized.json`

Before being added to the repository:

- The active webhook secret was replaced with `REDACTED`.
- The private webhook URL was replaced with `https://example.invalid/redacted-tines-webhook`.
- The file was scanned for personal email addresses, Bearer credentials, private Tines URLs, passwords, tokens, and API keys.

Anyone importing this file must configure their own webhook and update the internal test action with their own webhook URL.

Never commit active webhook URLs, secrets, credentials, tokens, or personal email addresses.
