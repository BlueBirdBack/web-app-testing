# web-app-testing

Reusable OpenClaw skill for testing web applications across **UI**, **UX**, **break-testing**, and **release QA**.

## What it includes

- `SKILL.md` — the core skill definition
- `references/prompts.md` — prompt templates for `agent-browser`, `browser-use`, and smoke-test flows
- `references/test-matrix.md` — release checklist, page-type matrix, and break-test ideas
- `references/severity-and-reporting.md` — severity rubric and issue reporting format
- `web-app-testing.skill` — packaged skill artifact

## Recommended stack

- **Playwright** for deterministic smoke and regression tests
- **agent-browser** for structured AI browser testing
- **browser-use** for exploratory UX and chaotic-user passes

If forced to choose one browser tool only, use **agent-browser**.

## Use cases

Use this skill when you want to:

- test a web app’s UI and UX
- run structured browser QA
- break-test forms, modals, tables, auth, and session flows
- check responsive/mobile behavior
- turn app flows into release checklists and severity-ranked findings

## Package

The packaged skill file is included as:

- `web-app-testing.skill`

## Created by

**Six ⚡**
