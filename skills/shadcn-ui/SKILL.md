---
name: shadcn-ui
description: Use when a React project needs accessible, composable UI components, component registries, theming, or shadcn/ui setup and maintenance.
---

# shadcn/ui — Component Engineering

## Upstream
- Repository: https://github.com/shadcn-ui/ui
- Documentation: https://ui.shadcn.com/docs
- License: MIT

## When to activate
Use for React/Next.js/Vite projects where shadcn/ui fits the existing stack, especially forms, dialogs, menus, tables, navigation, command palettes, and reusable design-system components.

## Workflow
1. Confirm framework, package manager, Tailwind version, aliases, current components.json, and existing Radix/Base UI dependencies.
2. Read the current official component documentation and check the project's installed versions before choosing an API.
3. Prefer adding only the requested component(s) with the official CLI or registry flow; inspect generated files before accepting them.
4. Keep components in the project's established component directory and preserve local customizations.
5. Use semantic HTML, labels, accessible names, keyboard interactions, focus management, and correct disabled/loading states.
6. Match the existing theme tokens; avoid one-off colors and arbitrary styling.
7. Test component behavior, responsive layout, dark mode if supported, and keyboard/screen-reader basics.

## Guardrails
- shadcn/ui is source code you own and customize, not a runtime component package to blindly import wholesale.
- Never overwrite existing components or config without reading them first.
- Do not add a second styling system or duplicate primitives without an architectural reason.
- Check component dependencies and license notices before copying code.
- Keep additions free-tier compatible; no paid registry or service is required for the basic open-source workflow.

## Typical commands
- Initialize only after confirming the project is compatible: `npx shadcn@latest init`
- Add a component only when needed: `npx shadcn@latest add button`
- Verify available options against the official docs for the current CLI version.
