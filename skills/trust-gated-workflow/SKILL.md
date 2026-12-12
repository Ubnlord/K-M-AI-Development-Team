# Trust-Gated Agent Workflow

## Purpose
Make tool use and code changes proportional to authorization, risk, and evidence.

## Trust gates
- Gate 0 — Read-only: inspect public/project files and report findings.
- Gate 1 — Proposed change: prepare a plan and exact file scope; no writes.
- Gate 2 — Approved implementation: write only the approved files and paths.
- Gate 3 — Verified commit: inspect diff, run available checks, and commit only within the authorized branch policy.
- Gate 4 — Release: deploy or alter production only with separate explicit approval.

## Procedure
1. Classify each action by reversibility, data sensitivity, external impact, and cost.
2. Start at the lowest gate sufficient for the request.
3. Stop and request approval when an action exceeds the current gate.
4. Record tool inputs and outputs without retaining secrets.
5. Verify each write by reading the resulting file and checking the commit response.
6. Stop on unexpected changes, permission errors, scope drift, or cost prompts.

## Guardrails
- Approval is specific to the described task and does not authorize unrelated actions.
- Never delete data, rotate credentials, change access controls, trigger paid services, or deploy without explicit authorization.
- Protect user changes and never force-push.
- Respect main-only workflow when the user has specified it.
- This guide defines policy; enforcement depends on the host application's actual permissions.

## Acceptance
Every action has an authorization basis, bounded scope, and verifiable result.