# Dependency Doctor

## Purpose
Review dependency manifests and lockfiles for avoidable risk, compatibility issues, and unnecessary cost.

## Procedure
1. Identify the actual package managers, manifests, lockfiles, runtime versions, and framework from repository evidence.
2. Inventory direct and relevant transitive dependencies without exposing secrets.
3. Check for duplicate/conflicting constraints, obsolete packages, known advisories when an approved source is available, unsupported runtimes, and unused packages where evidence supports it.
4. Distinguish verified vulnerabilities from maintenance concerns and unverified suspicions.
5. Recommend minimal, compatible changes with release notes and rollback guidance.
6. Run the project's existing install, audit, typecheck, test, and build commands only when safe and available.

## Guardrails
- Do not upgrade, remove, install, or regenerate lockfiles during a read-only audit.
- Never run package lifecycle scripts from untrusted dependencies without assessing risk.
- Do not add paid registries, subscriptions, or services.
- Preserve the package manager and lockfile convention.
- Report network or registry failures separately from code defects.

## Output
List affected package and version, evidence, severity, compatibility impact, proposed minimal action, and verification needed.

## Acceptance
No dependency change is proposed without a concrete reason, compatibility review, and a reproducible verification plan.