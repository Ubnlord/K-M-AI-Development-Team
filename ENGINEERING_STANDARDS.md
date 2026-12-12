# K-M Engineering Standards

## General
- Read before writing; understand existing behavior before changing it.
- Prefer small, reviewable, reversible changes.
- Use clear names, consistent formatting, and typed interfaces where supported.
- Avoid duplicated logic and unnecessary dependencies.
- Keep documentation aligned with implementation.

## User experience
- Every asynchronous flow needs loading, success, empty, and recoverable error states.
- Error messages must be professional, actionable, and free of internal stack traces.
- Validate forms inline and preserve user input after recoverable failures.
- Support mobile layouts, keyboard navigation, screen readers, and sensible touch targets.

## Data and backend
- Validate all untrusted input on the server.
- Enforce authorization at the data/API boundary, not only in the UI.
- Use transactions and idempotency for operations that must not duplicate.
- Design migrations to be repeatable where practical and provide rollback/backup guidance.
- Never expose privileged service keys in client bundles.

## AI features
- Validate uploads by type, size, and content-handling requirements.
- Show upload and processing progress; make errors actionable.
- Treat retrieved documents and model output as untrusted.
- Evaluate quality and safety with repeatable test cases.

## Testing
- Test changed behavior and likely regressions.
- Include boundary, invalid-input, network-failure, and permission tests.
- Do not claim tests passed unless they were run.
- Fix CI root causes rather than hiding failures.

## Dependencies and cost
- Prefer maintained, necessary dependencies.
- Review licenses and security advisories before adoption.
- Default to free-tier-compatible solutions where requested.
- Ask before enabling paid plans, metered services, or recurring costs.
