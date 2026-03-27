# Test Matrix

## Release checklist

### Core functionality
- homepage or app shell loads
- login works
- logout works
- deep links work
- critical create/edit/delete or checkout flow works
- required forms submit successfully
- success feedback is visible
- data refreshes after mutation

### UI integrity
- no obvious layout breakage
- no clipped buttons or hidden controls
- no text overflow in common views
- loading states are visible and understandable
- empty states exist and make sense
- disabled states are visually distinct
- modals open/close correctly

### UX quality
- main action is obvious
- first-time user can understand the page
- validation messages are useful
- recovery path exists after errors
- destructive actions are clearly labeled
- back-button behavior feels sane

### Auth/session
- expired session is handled cleanly
- unauthorized routes are blocked correctly
- refresh after login preserves session
- logout clears privileged state
- role-based permissions behave correctly
- multiple tabs do not create obvious state corruption

### Responsive/mobile
- mobile nav works
- content does not overflow horizontally
- tables remain usable or degrade gracefully
- modals remain closable on small screens
- sticky headers/footers do not cover content

### Break-test sanity
- double-submit does not create duplicate actions
- refresh during loading does not corrupt state
- invalid inputs fail safely
- offline/network failure states are visible
- repeated fast clicks do not wedge the UI

## Page-type matrix

### Marketing / landing page
Check:
- hero CTA visible
- nav links work
- mobile nav works
- layout/copy hierarchy is clear
- forms/widgets work

Best tools:
- Playwright for smoke
- browser-use for UX clarity

### Auth pages
Check:
- login
- signup
- forgot password
- invalid credentials
- loading states
- post-login redirect
- refresh after login
- back button after logout

Best tools:
- Playwright
- agent-browser

### Dashboard / app shell
Check:
- sidebar/nav behavior
- default landing state
- breadcrumbs/tab state
- skeleton/loading states
- refresh recovery

Best tools:
- agent-browser
- browser-use

### Forms / create-edit flows
Check:
- required fields
- validation timing
- helpful error copy
- keyboard flow/tab order
- paste behavior
- very long input
- unicode/emoji/symbols
- double-submit protection
- cancel/back behavior

Best tools:
- Playwright
- agent-browser

### Tables / search / filters
Check:
- sorting
- filtering
- pagination
- empty results
- row selection
- bulk actions
- sticky header behavior
- mobile degradation

Best tools:
- agent-browser
- Playwright

### Modals / drawers / overlays
Check:
- open/close behavior
- escape key behavior
- backdrop click behavior
- focus trap
- scroll locking
- stacked modal weirdness
- small-screen usability

Best tools:
- agent-browser
- browser-use

### File upload / download
Check:
- file picker works
- invalid file rejected clearly
- large file behavior
- upload progress feedback
- retry behavior
- downloaded file name/type sanity

Best tools:
- Playwright
- agent-browser

### Settings / profile / admin
Check:
- save/persist behavior
- permission boundaries
- destructive actions
- confirmation dialogs
- role-gated controls

Best tools:
- Playwright
- agent-browser

### Error / empty / offline states
Check:
- server error rendering
- empty states are useful
- retry buttons work
- offline behavior is understandable
- refresh recovery works

Best tools:
- agent-browser
- browser-use

## Break-test ideas

Use these against important flows:
- click submit twice quickly
- click other buttons while loading
- refresh mid-request
- navigate away mid-request, then return
- open same item in two tabs
- paste massive text into inputs
- use emoji / Chinese / weird punctuation
- remove required values after partial completion
- resize from desktop to mobile mid-flow
- simulate offline mode before final submit
- trigger browser back/forward aggressively
- keep stale page open and act after backend state changed

## Minimum viable plan for a new app

### Tier 1 — must run
- Playwright smoke suite
- agent-browser structured QA on the main flow

### Tier 2 — should run
- agent-browser break-test pass
- mobile viewport pass

### Tier 3 — nice to run
- browser-use exploratory UX pass
- browser-use chaotic user pass
