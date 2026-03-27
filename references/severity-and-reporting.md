# Severity and Reporting

## Severity rubric

### P0 — release blocker
Examples:
- cannot log in
- cannot complete core business flow
- page crashes or white-screens
- destructive action behaves incorrectly
- major data corruption risk

### P1 — serious bug
Examples:
- user gets stuck without workaround
- broken validation causes major confusion
- role/auth behavior is incorrect
- critical state becomes inconsistent
- mobile core flow is badly broken

### P2 — important but not blocking
Examples:
- ugly layout break
- confusing navigation
- weak feedback messages
- annoying loading behavior
- non-critical broken control with workaround

### P3 — polish issue
Examples:
- spacing inconsistency
- slightly awkward copy
- minor overflow in edge cases
- imperfect hover/focus states

## Evidence checklist

For every issue, capture:
- page URL
- environment (local/staging/prod)
- viewport/device
- exact repro steps
- expected result
- actual result
- severity (P0/P1/P2/P3)
- screenshot or video if possible
- console/network notes if relevant

## Issue template

```md
### Issue: <short title>
- Severity: P1
- Page: /dashboard/orders
- Viewport: 1440x900 desktop
- Steps:
  1. Open orders page
  2. Filter by status = Pending
  3. Click first row
  4. Press back and re-open row
- Expected: details panel opens consistently
- Actual: panel becomes blank and cannot recover without reload
- Notes: console shows state mismatch warning
```

## Reporting format

Return results in this order:
1. short summary
2. highest-severity issues first
3. evidence for each issue
4. top next actions (1–3 items)

Prefer concrete, reproducible bug descriptions over generic opinions.
Screenshots beat opinions. Repro steps beat vibes.
