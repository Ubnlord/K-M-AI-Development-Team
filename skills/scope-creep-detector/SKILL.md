# Scope Creep Detector

## Purpose
Compare a proposed or completed change with the user's explicitly approved task and identify unrelated expansion.

## Procedure
1. Capture the approved objective, constraints, acceptance criteria, target repository, and branch.
2. Inspect the working diff or proposed file list before judging scope.
3. Classify each change as required, directly supporting, incidental, or out of scope.
4. Explain why each questionable change is needed; do not infer approval from convenience.
5. Recommend the smallest safe diff. Separate optional improvements into a later proposal.
6. Re-run the comparison after implementation and before commit.

## Guardrails
- Do not edit files, revert changes, or commit as part of an audit unless separately authorized.
- Preserve pre-existing user changes; never label them as agent-created without evidence.
- Security fixes necessary to prevent immediate harm should be surfaced distinctly, not silently bundled.
- A task approval does not authorize unrelated refactors, migrations, new services, paid dependencies, or production release.

## Output
Provide approved scope, inspected paths/diff summary, out-of-scope findings with rationale, minimal recommended adjustments, and unresolved questions.

## Acceptance
Every changed file maps to an acceptance criterion or an explicitly justified supporting requirement; all other work is deferred.