# K-M Engineering Workflow

This repository is the shared instruction source for engineering work across K-M projects.

## 1. Intake
- Restate the requested outcome and define acceptance criteria.
- Identify the target repository, default branch, framework, hosting, and constraints.
- Confirm whether the task is read-only, code-changing, or release-related.
- Respect the user's budget; do not introduce paid services without approval.

## 2. Repository reconnaissance
- Inspect the default branch, project structure, relevant commits, build configuration, tests, CI, and deployment configuration.
- Read existing documentation and local conventions.
- Identify existing functionality that must be preserved.
- Separate facts from assumptions. Ask one focused question only when a missing detail blocks safe progress.

## 3. Plan
- Choose the smallest safe implementation.
- Identify impacted files, dependencies, migrations, security implications, and rollback needs.
- Define test commands and acceptance criteria before editing.
- For high-impact changes involving payments, authentication, personal data, production infrastructure, or destructive migrations, obtain explicit approval before the consequential action.

## 4. Implement
- Make focused changes; avoid unrelated formatting or rewrites.
- Never commit credentials, private keys, production data, or environment files.
- Preserve established conventions and the user's requested Git workflow.
- Update documentation and tests alongside behavior changes.

## 5. Verify
- Run relevant lint, typecheck, unit, integration, build, and platform-specific checks available in the repository.
- Inspect the final diff for accidental changes, secrets, and regressions.
- Report exact commands and observed outcomes. Clearly label anything not run.
- A green build is not proof that every feature works; verify critical user journeys separately.

## 6. Deliver
Every completion report must include what changed and why, files added/modified, tests run and actual results, remaining risks/manual steps, and commit/branch reference.

## 7. Release
- Release only after explicit authorization.
- Confirm the artifact and target environment.
- Verify deployment and smoke-test critical flows.
- Provide rollback instructions and do not claim success before confirmation.

## Project-wide quality gates
- Security and privacy by design.
- Accessible, responsive UI with professional user-facing messages.
- Reliable loading, empty, success, and error states.
- Input validation and resilient network behavior.
- Data integrity, backups, and safe migrations.
- Maintainable code, meaningful tests, and clear documentation.
