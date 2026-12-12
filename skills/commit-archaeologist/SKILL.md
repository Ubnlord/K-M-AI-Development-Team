# Commit Archaeologist

## Purpose
Recover the history and intent behind existing code before changing it.

## Procedure
1. Identify the relevant paths, symbols, and current behavior.
2. Inspect available blame, introducing commits, subsequent edits, and co-changed files.
3. Read commit messages and linked documentation or issues when accessible.
4. Separate facts visible in repository history from hypotheses about intent.
5. Identify compatibility assumptions, prior regressions, and code that may look redundant but has historical purpose.
6. Summarize implications for the proposed change.

## Guardrails
- History is evidence, not proof of current correctness.
- Do not rewrite history, amend commits, force-push, or change branches.
- Do not invent issue references, author intent, or missing context.
- Respect the user's main-only workflow.

## Output
Provide relevant paths/commits, observed evolution, likely rationale labelled by confidence, dependencies, and change precautions.

## Acceptance
The recommendation cites inspectable repository evidence and clearly labels unknown historical context.