---
name: web-app-testing
description: Structured QA and exploratory testing for web applications. Use when the user wants to test a web app’s UI/UX, run smoke or regression checks, do break-testing, audit auth/session/form/table/modal/responsive behavior, create browser-testing prompts or checklists, compare browser testing tools, or turn app flows into a release-readiness test plan with severity-ranked findings.
---

# Web App Testing

## Overview

Use this skill to test web apps in layers: deterministic regression, structured AI-driven browser QA, and exploratory UX passes. Default tool choice: **agent-browser** for one-tool browser testing; use **Playwright** as the CI backbone; add **browser-use** for exploratory UX and “confused user” passes.

## Tool selection

- Need deterministic CI/regression or maintained test code → use **Playwright**. If tests need to be authored or updated, delegate to a coding agent or edit the project tests directly.
- Need structured browser-driven QA with repeatable steps → use **agent-browser**.
- Need exploratory UX, confusion/falloff analysis, or chaotic-user behavior → use **browser-use**.
- Need one browser tool only → choose **agent-browser**.
- Need a lean experiment or highly specialized browser/API bridge → treat **kuri** and one-off bridge repos as secondary options, not the first pick for general web-app QA.

## Workflow

### 1. Define the surface

Collect or infer only what is needed to test well:
- environment: local / staging / prod
- main routes or page types
- auth roles
- critical business flows
- required devices / viewports
- release-risk areas

If any of those are missing and materially change the test plan, ask for the minimum missing detail.

### 2. Choose the pass type

Pick one or more of:
- smoke / regression
- structured QA
- break-test
- exploratory UX

Read the matching reference files:
- `references/test-matrix.md` for page-specific checks, break-test ideas, and release checklist
- `references/prompts.md` for copy-paste prompts
- `references/severity-and-reporting.md` for severity rubric and issue format

### 3. Run the passes

Start with the critical path in this order unless the user says otherwise:
1. auth
2. app shell / landing page / dashboard
3. primary create-edit-delete or checkout flow
4. tables, search, filters
5. modals, drawers, overlays
6. responsive / mobile
7. empty, error, offline, retry states

Prefer reproducible steps over vague commentary. Capture URLs, viewport, steps, expected vs actual, severity, and evidence.

### 4. Report like QA, not like vibes

Return:
- short summary
- prioritized issues by severity
- evidence
- concrete next steps (top 1–3 fixes or next tests)

## Default recommendations

- **One tool:** `agent-browser`
- **Two tools:** `agent-browser` + `browser-use`
- **Production stack:** `Playwright` + `agent-browser` + `browser-use`

## Comparison shorthand

- **Playwright** → deterministic, CI-safe, regression backbone
- **agent-browser** → best single tool for controlled AI browser testing
- **browser-use** → best add-on for exploratory UX and chaotic-user passes
- **kuri** → promising and lean, but more experimental for general QA
- **Specialized bridge repos** → interesting ideas, weaker default choice for broad app testing

## References

- `references/test-matrix.md` — release checklist, page-type matrix, break-test ideas, minimum viable plan
- `references/prompts.md` — prompt templates for `agent-browser` and `browser-use`
- `references/severity-and-reporting.md` — severity rubric, evidence checklist, issue template
