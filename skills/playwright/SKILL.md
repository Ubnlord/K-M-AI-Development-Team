---
name: playwright
description: Use when testing web applications in a real browser, automating user journeys, checking responsive layouts, validating forms and navigation, or diagnosing browser-visible regressions.
---

# Playwright — Browser QA and Automation

## Upstream
- Repository: https://github.com/microsoft/playwright
- Documentation: https://playwright.dev
- License: Apache-2.0

## When to activate
Use for end-to-end tests, browser automation, smoke tests, cross-browser checks, screenshots, traces, and regression verification of web applications.

## Workflow
1. Inspect the project's existing test runner, package manager, scripts, CI, and supported browsers. Reuse existing Playwright setup when present.
2. Define acceptance criteria and the user journey before writing tests.
3. Prefer user-facing locators such as role, label, placeholder, and text; use test IDs only when appropriate.
4. Use Playwright Test fixtures and isolated browser contexts. Avoid arbitrary sleeps; rely on auto-waiting and web-first assertions.
5. Cover success, validation errors, empty states, network failures, permissions, and mobile viewport behavior for critical flows.
6. Capture traces/screenshots on failure where practical; never store real user credentials or production personal data in test artifacts.
7. Run relevant tests, inspect failures, and report exactly which browsers and journeys were tested.

## Example
```ts
import { test, expect } from "@playwright/test";

test("sign-in form exposes accessible controls", async ({ page }) => {
  await page.goto("/");
  await expect(page.getByRole("heading", { name: /sign in/i })).toBeVisible();
  await expect(page.getByLabel(/email/i)).toBeVisible();
  await expect(page.getByLabel(/password/i)).toBeVisible();
});
```

## Typical commands
- Add to a compatible Node project: `npm init playwright@latest`
- Run tests: `npx playwright test`
- Run a selected project/browser: `npx playwright test --project=chromium`
- Open a trace: `npx playwright show-trace trace.zip`

## Guardrails
- Never run destructive actions against production data. Use isolated test accounts and staging environments.
- Keep secrets in environment variables or CI secret stores; do not commit auth state files.
- Browser automation must respect the target site's authorization and terms.
- Installing browser binaries consumes disk and CI minutes; use only required browsers.
- Do not claim a flow passed without executing it and inspecting the result.
