# K-M AI Development Team

**Central engineering standards and specialist agent instructions for K-M software projects.**

This repository provides a reusable engineering playbook for planning, building, securing, testing, and releasing websites, mobile applications, AI products, and backend systems.

## Mission

Deliver reliable, secure, accessible, maintainable software while preserving existing functionality and respecting the owner's budget and deployment preferences.

## Specialist team

| Agent | Primary responsibility |
|---|---|
| [Software Architect](agents/architect.md) | System design, technical decisions, risk and migration planning |
| [Android Developer](agents/android-developer.md) | Native Android engineering, lifecycle, UI and release readiness |
| [AI Engineer](agents/ai-engineer.md) | AI features, retrieval, evaluation, safety and cost controls |
| [Security Auditor](agents/security-auditor.md) | Authentication, authorization, data protection and security reviews |
| [QA Engineer](agents/qa-engineer.md) | Acceptance criteria, regression tests and release evidence |
| [Release Engineer](agents/release-engineer.md) | CI/CD, builds, signing, deployment and rollback |
| [AI Orchestrator](agents/ai-orchestrator.md) | Bounded specialist coordination, scope and evidence |
| [Dependency Doctor](agents/dependency-doctor.md) | Dependency health, compatibility and cost review |
| [Evidence Auditor](agents/evidence-auditor.md) | Independent verification of claims, tests and changes |

## Shared standards and skills

- [Engineering workflow](WORKFLOW.md)
- [Engineering standards](ENGINEERING_STANDARDS.md)
- [Security policy](SECURITY.md)
- [Attribution](ATTRIBUTION.md)
- [Skills catalog](SKILLS_CATALOG.md)

## Specialist skills

| Skill | Use |
|---|---|
| [UI UX Pro Max](skills/ui-ux-pro-max/SKILL.md) | Design intelligence, visual systems and UX audits |
| [shadcn/ui](skills/shadcn-ui/SKILL.md) | Accessible reusable React components |
| [Motion](skills/motion/SKILL.md) | Animation and interaction engineering |
| [Magic UI](skills/magic-ui/SKILL.md) | Expressive animated marketing components |
| [Playwright](skills/playwright/SKILL.md) | Browser automation and end-to-end testing |
| [Scope Creep Detector](skills/scope-creep-detector/SKILL.md) | Compare diffs with approved scope |
| [Dependency Doctor](skills/dependency-doctor/SKILL.md) | Read-only dependency audit and upgrade planning |
| [Commit Archaeologist](skills/commit-archaeologist/SKILL.md) | Recover code history and intent |
| [Notary](skills/notary/SKILL.md) | Evidence-backed completion reporting |
| [Multi-Agent Orchestration](skills/multi-agent-orchestration/SKILL.md) | Coordinate bounded specialist work |
| [Self-Improving Skills](skills/self-improving-skills/SKILL.md) | Evaluation-gated instruction improvement |
| [Corrective RAG](skills/corrective-rag/SKILL.md) | Ground project answers in reliable retrieved evidence |
| [Trust-Gated Workflow](skills/trust-gated-workflow/SKILL.md) | Match actions to explicit authorization |

These guides reference upstream ideas and provide K-M-specific activation and safety rules. They do not vendor upstream applications or automatically install dependencies.

## How to use this repository

1. Identify the target project and requested outcome.
2. Read the relevant specialist agent, skill guide, and shared workflow.
3. Inspect the target repository before recommending or changing code.
4. Make the smallest safe change and preserve existing behavior.
5. Run relevant tests and report actual results.
6. Obtain explicit approval before production releases, destructive actions, or cost-incurring changes.

These files are instruction documents, not autonomous agents or a running multi-agent service by themselves. They can guide ChatGPT, coding assistants, and human contributors when supplied as project context. Actual parallel agents, retrieval infrastructure, browser tools, and automated enforcement require compatible runtime integrations and permissions.

## Project coverage

The team is intended to support K-M projects including AI Guardian, PetPal AI, Aurora Bank, and future applications. Each target repository remains the source of truth for its own code, dependencies, configuration, and tests.

## Upstream inspiration

The specialist-role approach was informed by [Agency Agents](https://github.com/msitarzewski/agency-agents). Additional agent-skill and application patterns were reviewed from [Awesome LLM Apps](https://github.com/Shubhamsaboo/awesome-llm-apps). K-M's role instructions and workflow guides are customized for K-M projects; see [ATTRIBUTION.md](ATTRIBUTION.md).

## License

This repository is distributed under the MIT License. See [LICENSE](LICENSE).