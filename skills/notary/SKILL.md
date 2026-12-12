# Notary: Evidence-Backed Reporting

## Purpose
Ensure every reported number, test result, status, and completion claim has a checkable source.

## Procedure
1. Convert each material completion claim into a verifiable assertion.
2. Record the exact command, tool result, commit/file reference, timestamp when available, and relevant environment.
3. Distinguish observed results, inferred conclusions, and untested assumptions.
4. For test claims, capture exit status and meaningful output; do not equate a command being started with passing.
5. For repository edits, report exact paths and commit SHA returned by GitHub.
6. For deployment claims, require deployment-provider confirmation and a smoke test.

## Guardrails
- Never fabricate logs, metrics, citations, test output, commit IDs, or deployment status.
- Redact secrets, personal data, and sensitive operational details.
- A green build does not prove every user journey works.
- If evidence is unavailable, state "not verified".

## Output
A claim/evidence table with status (verified, failed, not run, or unknown), source, and limitations.

## Acceptance
Every material success claim is traceable to evidence available to the reviewer.