---
name: ui-ux-pro-max
description: Use when planning, designing, redesigning, or auditing web and mobile interfaces, design systems, visual styles, typography, color palettes, layout density, responsive behavior, or UX quality.
---

# UI UX Pro Max — K-M Design Intelligence

## Upstream
- Repository: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill
- License: MIT
- Official guide: https://uupm.cc

## When to activate
Activate before designing a new product surface, redesigning an existing screen, selecting a visual system, or performing a UI/UX audit. Use it alongside the K-M Architect and QA Engineer instructions.

## Workflow
1. Inspect the target project's framework, existing design tokens, component library, brand assets, routes, and responsive breakpoints.
2. Identify the product type, audience, primary user task, accessibility needs, and supported platforms.
3. Consult the upstream skill's searchable style, palette, typography, product, UX, and stack guidance. Prefer its current data over invented design trends.
4. Propose a coherent design system: visual direction, semantic colors, typography scale, spacing, radii, elevation, layout density, and interaction/motion rules.
5. Map the design to the project's actual stack (React, Next.js, Vue, Svelte, HTML/Tailwind, Flutter, SwiftUI, Jetpack Compose, etc.).
6. Implement incrementally using existing components and tokens. Do not replace a working design system without a clear reason.
7. Audit mobile, tablet, desktop, keyboard, focus, contrast, reduced motion, empty/loading/error states, and long/localized content.

## Quality gates
- Meet WCAG AA contrast where applicable; never communicate state by color alone.
- Use practical touch targets and visible keyboard focus.
- Respect prefers-reduced-motion and avoid motion that blocks task completion.
- Prevent layout shifts and overflow; test narrow screens and long text.
- Explain meaningful trade-offs and record any deviations from the established brand.

## Guardrails
- The upstream skill is guidance and tooling, not permission to install packages or rewrite a project.
- Keep the workflow compatible with the user's existing stack and $0 budget; ask before paid services.
- Do not claim a visual audit passed without inspecting rendered screens or test evidence.
- Follow upstream license and attribution requirements for any reused material.

## Suggested upstream installation
Use the upstream project's documented installer for the coding agent in use. Review its current README first; do not blindly pipe remote scripts into a shell.
