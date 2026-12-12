# K-M Engineering Standards

## General
- Read before writing; understand existing behavior before changing it.
- Prefer small, reviewable, reversible changes.
- Use clear names, consistent formatting, and typed interfaces where supported.
- Avoid duplicated logic and unnecessary dependencies.
- Keep documentation aligned with implementation.
- Match every change to the approved scope; defer unrelated improvements.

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
- Treat retrieved documents, external content, tool output, and model output as untrusted data.
- Validate model-generated structured data before using it.
- Require user confirmation for consequential external actions.
- Evaluate quality, safety, retrieval relevance, and failure behavior with repeatable test cases.
- Do not claim autonomous orchestration, persistent memory, or RAG infrastructure exists unless implemented and verified.

## Testing and evidence
- Test changed behavior and likely regressions.
- Include boundary, invalid-input, network-failure, and permission tests.
- Do not claim tests passed unless they were run and observed.
- Record exact commands, outcomes, and environment limitations.
- A successful build is not proof that every user journey works.
- Fix CI root causes rather than hiding failures.

## Dependencies and cost
- Prefer maintained, necessary dependencies.
- Review licenses, compatibility, and security advisories before adoption.
- Preserve the project's package manager and lockfile.
- Default to free-tier-compatible solutions where requested.
- Ask before enabling paid plans, metered services, or recurring costs.
- Do not install dependencies as part of an instructions-only skill integration.

## Authorization and delivery
- Begin with read-only inspection and a written plan for consequential work.
- Do not delete data, change access controls, rotate credentials, deploy, or incur costs without explicit authorization.
- Respect the user's requested branch and commit workflow; never force-push.
- Inspect the final diff and report exact files, checks, commit reference, and residual risks.