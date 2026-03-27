# Prompt Templates

Use these as starting points. Tighten scope when the app or release is narrow.

## agent-browser — structured QA pass

```text
Test this web app in a structured way.

Goals:
1. Find broken UI behavior
2. Find state/session bugs
3. Find validation and feedback issues
4. Find layout issues on desktop and mobile

Instructions:
- Be precise and reproducible
- Prefer exact repro steps over vague comments
- Classify issues as P0/P1/P2/P3
- Capture page URLs and state transitions
- Focus on real bugs and meaningful UX problems

Test areas:
- login/auth
- main navigation
- core form flows
- table/filter/search flows
- modal/drawer behavior
- back/refresh/session behavior
- responsive/mobile behavior

Return:
- summary
- issue list
- repro steps
- severity
- suggested next action
```

## agent-browser — break-test pass

```text
Try to break this web app without being random.

Focus on:
- double-submit
- invalid inputs
- rapid clicking
- refresh during loading
- back-button behavior
- stale state across tabs
- empty/error/offline states
- modal and overlay edge cases

Be systematic.
For each issue found, provide:
- title
- severity
- steps to reproduce
- expected vs actual result
- whether it is likely frontend, state-management, or API-related
```

## browser-use — exploratory UX pass

```text
Use this app like a first-time user with no context.
Try to complete the main task.

While doing so, identify:
- confusion
- hesitation points
- hidden actions
- misleading labels
- dead ends
- weak feedback
- moments where a normal user would get annoyed or lost

Prioritize UX friction over technical speculation.
Return the top issues ranked by impact.
```

## browser-use — chaotic user pass

```text
Behave like an impatient, slightly careless user.
Click around fast, switch context, retry actions, and attempt the main flows in a messy way.

Look for:
- inconsistent state
- weird loading behavior
- duplicated actions
- lost work
- confusing recovery
- UI that technically works but feels bad

Return concrete issues with examples.
```

## Playwright smoke suite checklist

```text
Critical smoke paths:
1. Load app
2. Log in
3. Reach main dashboard
4. Complete main business action
5. Validate success state
6. Log out

Also verify:
- no major console errors
- main CTA visible
- one responsive/mobile snapshot
```
