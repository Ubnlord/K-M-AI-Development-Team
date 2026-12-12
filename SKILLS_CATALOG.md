# K-M Developer Skills Library

Thirteen specialist skills support design, UI construction, motion, browser QA, repository analysis, agent coordination, retrieval, and verification. K-M-authored guides reference canonical upstream projects where applicable; they do not vendor entire upstream repositories.

## Skills

| Skill | Use it for | K-M guide | Canonical upstream / inspiration |
|---|---|---|---|
| UI UX Pro Max | Design systems, UX decisions, responsive UI and audits | [SKILL.md](skills/ui-ux-pro-max/SKILL.md) | https://github.com/nextlevelbuilder/ui-ux-pro-max-skill |
| shadcn/ui | Accessible React components and theming | [SKILL.md](skills/shadcn-ui/SKILL.md) | https://github.com/shadcn-ui/ui |
| Motion | React/JavaScript animation and interactions | [SKILL.md](skills/motion/SKILL.md) | https://github.com/motiondivision/motion |
| Magic UI | Animated marketing and landing-page components | [SKILL.md](skills/magic-ui/SKILL.md) | https://github.com/magicuidesign/magicui |
| Playwright | Browser automation and end-to-end QA | [SKILL.md](skills/playwright/SKILL.md) | https://github.com/microsoft/playwright |
| Scope Creep Detector | Compare proposed/final diffs with approved scope | [SKILL.md](skills/scope-creep-detector/SKILL.md) | https://github.com/Shubhamsaboo/awesome-llm-apps/tree/main/agent_skills/scope-creep-detector |
| Dependency Doctor | Dependency inventory, risk and upgrade planning | [SKILL.md](skills/dependency-doctor/SKILL.md) | https://github.com/Shubhamsaboo/awesome-llm-apps/tree/main/agent_skills/dependency-doctor |
| Commit Archaeologist | Trace code history and likely intent | [SKILL.md](skills/commit-archaeologist/SKILL.md) | https://github.com/Shubhamsaboo/awesome-llm-apps/tree/main/agent_skills/commit-archaeologist |
| Notary | Checkable evidence for reported results | [SKILL.md](skills/notary/SKILL.md) | https://github.com/Shubhamsaboo/awesome-llm-apps/tree/main/agent_skills/notary |
| Multi-Agent Orchestration | Advisor, orchestrator, worker and verifier coordination | [SKILL.md](skills/multi-agent-orchestration/SKILL.md) | https://github.com/Shubhamsaboo/awesome-llm-apps |
| Self-Improving Skills | Evaluation-gated skill improvement proposals | [SKILL.md](skills/self-improving-skills/SKILL.md) | https://github.com/Shubhamsaboo/awesome-llm-apps/tree/main/agent_skills/self-improving-agent-skills |
| Corrective RAG | Evidence grading, retrieval retry and grounded answers | [SKILL.md](skills/corrective-rag/SKILL.md) | https://github.com/Shubhamsaboo/awesome-llm-apps/tree/main/rag_tutorials/corrective_rag |
| Trust-Gated Workflow | Authorization gates and audit trail discipline | [SKILL.md](skills/trust-gated-workflow/SKILL.md) | https://github.com/Shubhamsaboo/awesome-llm-apps/tree/main/advanced_ai_agents/multi_agent_apps/trust_gated_agent_team |

## Specialist agents

- [AI Orchestrator](agents/ai-orchestrator.md) — bounded coordination, task scope and verification.
- [Dependency Doctor](agents/dependency-doctor.md) — package health and compatibility review.
- [Evidence Auditor](agents/evidence-auditor.md) — independent evidence and delivery checks.

## Recommended activation order

1. **Architect and Scope Creep Detector** — understand the system and constrain the task.
2. **Relevant domain specialist** — choose AI, Android, security, frontend, or backend expertise.
3. **Dependency Doctor / Commit Archaeologist** — activate when package risk or historical context matters.
4. **UI UX Pro Max / shadcn/ui / Motion / Magic UI** — only for compatible UI work and framework stacks.
5. **Playwright and QA Engineer** — verify critical user journeys where browser testing is supported.
6. **Notary and Evidence Auditor** — verify completion claims and report limitations.
7. **AI Orchestrator** — coordinate multi-specialty work when the host runtime supports it.

These skills are complementary, not mandatory dependencies. shadcn/ui and Magic UI are React-oriented; they are not a reason to migrate an Android, Flutter, Vue, or plain HTML project.

## Use rules

- Read the relevant K-M skill before using the upstream project.
- Inspect the target repository and installed versions before adding dependencies.
- Preserve existing product behavior, design tokens, and framework choices.
- Prefer free/open-source functionality; do not introduce paid plans or private registries without explicit approval.
- Review upstream documentation and license notices at the time of use; upstream APIs and terms can change.
- Attribute copied source code and preserve required notices.
- Never claim a UI audit, browser test, agent execution, or retrieval operation passed without actual evidence.
- Self-improvement is proposal-only until the user approves the exact change.

## Maintenance

Upstream repositories remain the source of truth for their code, releases, documentation, and license terms. K-M's skill guides are operational summaries, not copies of upstream source code. Recheck upstream guidance when adopting a new major version.