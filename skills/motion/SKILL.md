---
name: motion
description: Use when adding purposeful animation, transitions, gestures, layout transitions, scroll-linked effects, or micro-interactions to JavaScript and React interfaces.
---

# Motion — Animation Engineering

## Upstream
- Repository: https://github.com/motiondivision/motion
- Documentation: https://motion.dev
- License: MIT

## When to activate
Use when a web interface needs polished transitions, gesture feedback, animated layout changes, or scroll-linked effects. Prefer CSS for simple transitions; use Motion when orchestration or interaction makes it worthwhile.

## Workflow
1. Inspect the current framework, animation dependencies, browser support, and existing motion conventions.
2. Define the user purpose of each animation (feedback, continuity, hierarchy, or orientation).
3. Use the current Motion documentation and the correct package entry point. For React, the current package commonly exposes imports from `motion/react`.
4. Keep animations short, interruptible, and tied to user intent. Avoid animating large areas or expensive layout properties when transform/opacity will work.
5. Respect `prefers-reduced-motion`; provide a meaningful reduced-motion experience rather than simply hiding essential information.
6. Ensure keyboard and touch interactions remain usable and content remains accessible without animation.
7. Check performance on lower-powered mobile devices and avoid unnecessary animation loops.

## Guardrails
- Do not introduce Motion when native CSS is simpler.
- Do not animate every element or delay access to primary actions.
- Avoid scroll-jacking, flashing, motion sickness triggers, and layout thrashing.
- Check package version and official API before copying examples.
- Basic Motion is open source under MIT; do not assume Motion+ premium components or private registry access is free.
