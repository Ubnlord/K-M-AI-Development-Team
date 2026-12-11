# K-M Developer Skills Library

Five specialist skills added for design, UI construction, motion, and browser QA. These are K-M-authored operating guides that reference the canonical upstream projects; they do not mirror or vendor entire upstream repositories.

## Skills

| Skill | Use it for | K-M guide | Canonical upstream | License |
|---|---|---|---|---|
| UI UX Pro Max | Design systems, UX decisions, responsive UI and audits | [SKILL.md](skills/ui-ux-pro-max/SKILL.md) | https://github.com/nextlevelbuilder/ui-ux-pro-max-skill | MIT |
| shadcn/ui | Accessible React components and theming | [SKILL.md](skills/shadcn-ui/SKILL.md) | https://github.com/shadcn-ui/ui | MIT |
| Motion | React/JavaScript animation and interactions | [SKILL.md](skills/motion/SKILL.md) | https://github.com/motiondivision/motion | MIT |
| Magic UI | Animated marketing and landing-page components | [SKILL.md](skills/magic-ui/SKILL.md) | https://github.com/magicuidesign/magicui | MIT |
| Playwright | Browser automation and end-to-end QA | [SKILL.md](skills/playwright/SKILL.md) | https://github.com/microsoft/playwright | Apache-2.0 |

## Recommended activation order

1. **UI UX Pro Max** — define the visual system and UX requirements.
2. **shadcn/ui** — implement accessible reusable components when the project uses a compatible React stack.
3. **Motion** — add purposeful transitions and interaction feedback.
4. **Magic UI** — add selected expressive sections; avoid visual overload.
5. **Playwright** — verify critical user journeys and regressions in a real browser.

These skills are complementary, not mandatory dependencies. A project should use only the tools compatible with its framework and requirements. For example, shadcn/ui and Magic UI are React-oriented; they are not a reason to migrate an Android, Flutter, Vue, or plain HTML project.

## Use rules

- Read the relevant K-M skill before using the upstream project.
- Inspect the target repository and installed versions before adding dependencies.
- Preserve existing product behavior, design tokens, and framework choices.
- Prefer free/open-source functionality; do not introduce paid plans or private registries without explicit approval.
- Review upstream documentation and license notices at the time of use; upstream APIs and terms can change.
- Attribute copied source code and preserve required notices.
- Never claim a UI audit or browser test passed without actual evidence.

## Maintenance

The upstream repositories remain the source of truth for their code, releases, documentation, and license terms. K-M's skill guides are operational summaries, not copies of upstream source code. Recheck upstream guidance when adopting a new major version.
