# Self-Improving Skills (Evaluation-Gated)

## Purpose
Improve K-M instructions through measured evaluation, not uncontrolled self-modification.

## Procedure
1. Select a specific skill and identify a measurable failure or improvement opportunity.
2. Build representative test cases: normal, edge, adversarial, and failure inputs.
3. Record baseline expected behavior and actual results.
4. Draft a minimal proposed instruction change in a separate proposal.
5. Re-run the same tests and compare regressions, clarity, safety, and usefulness.
6. Present the diff, evidence, trade-offs, and rollback option to the user.
7. Apply changes only after explicit approval; preserve prior content in version history.

## Guardrails
- Never rewrite or commit skill instructions autonomously.
- Do not optimize for benchmark scores by weakening safety, privacy, or approval boundaries.
- Do not upload private project data to external models or services without authorization.
- Prefer free local/repository-based evaluation; no paid API or service without approval.
- Keep attribution and license notices for reused material.

## Output
Baseline, test set, proposed diff, before/after results, regressions, and approval status.

## Acceptance
An improvement is supported by repeatable evidence and remains subject to human review.