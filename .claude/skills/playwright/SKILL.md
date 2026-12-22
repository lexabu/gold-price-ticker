---
name: playwright-global
description: Browser automation testing with Playwright. Use for UI testing, E2E testing,
  or automating browser interactions. (Global)
argument-hint:
- test-description
metadata:
  openclaw:
    user-invocable: true
    requires:
      bins:
      - node
      - npx
permalink: project-context/skills/playwright/skill
tags:
  - claude-code
---

# Playwright E2E Tests

This app's E2E tests live in `tests/e2e/`. They run against `npm run dev` on http://localhost:3000, or against `BASE_URL` when it is set. `pages/storefront-ticker.spec.ts` also needs `STOREFRONT_URL` (a store with the app installed and the ticker enabled) and skips itself without it. `playwright.config.ts` holds retries, timeouts and reporters; reports go to `test-results/`.

- Run: `npm run test:e2e` (UI mode: `npm run test:e2e:ui`, debug: `npm run test:e2e:debug`)
- Prefer stable locators (`data-testid`, then class, then text) and web-first assertions over fixed waits.
