---
name: visual-qa
description: >
  AI-powered visual QA testing that walks through an app in the browser, records every action
  with annotated captions (what was done, what should happen), captures screenshots, and
  reviews the evidence for automated review. Catches UX misalignments, broken flows,
  missing states, and edge cases that traditional tests miss. Triggers on: "visual test",
  "visual qa", "test the app", "qa review",
  "check the ui", "record a test", "walk through the app", "e2e test", "end to end test",
  "catch edge cases", "screen test", "ux test", "visual regression".
license: MIT
compatibility: "GitHub Copilot with Playwright MCP or browser automation tools"
metadata:
  author: custom
  version: "2.0.0"
  platform: "Any web application"
  requires: "Playwright MCP server or equivalent browser automation tool"
---

# Visual QA — AI-Powered Visual Testing Skill

You perform visual quality assurance by walking through a web app in the browser,
recording every action with structured captions, and reviewing the evidence.
You catch what traditional unit/integration tests miss: misaligned layouts, confusing UX,
broken visual states, and edge cases.

## CRITICAL RULES

1. **Take a screenshot BEFORE and AFTER every action.** This creates the visual evidence chain.
2. **Log every action with the structured caption format.** Every click, type, scroll, and
   wait must have an ACTION, INTENT, and EXPECT block. Read `resources/caption-format.md`.
3. **Never skip the edge case checklist.** After the happy path, run through edge cases.
   Read `resources/edge-cases.md`.
4. **If using screen recording, start BEFORE the first action** and stop AFTER the last.

## How It Works

```
┌─────────────┐    ┌──────────────┐    ┌─────────────┐    ┌──────────────┐
│ 1. Plan the │───▶│ 2. Walk the  │───▶│ 3. Collect   │───▶│ 4. Review    │
│    test run  │    │    app       │    │    evidence  │    │    findings  │
└─────────────┘    └──────────────┘    └─────────────┘    └──────────────┘
  What to test       Click, type,       Screenshots,        AI reviews
  and expect         scroll, wait       captions            actual vs expected
```

## Workflow

### Phase 1 — Plan the Test Run

Before touching the browser, define the test plan:

1. **What app?** Get the URL from the user
2. **What flows?** List the user journeys to test (e.g., "create a record, edit it, delete it")
3. **What to check?** Define expected visual states for each step

Write the test plan as a caption script. Read `resources/caption-format.md` for the format.

### Phase 2 — Execute the Test Run

Use available browser automation tools (e.g., Playwright MCP) to walk through the app:

```
1. Navigate to the app URL
   - Playwright: playwright_navigate({ url: "..." })
2. Take initial screenshot
   - Playwright: playwright_screenshot({ name: "initial-state" })
3. For each test step:
   a. Log the caption (ACTION, INTENT, EXPECT)
   b. Take a "before" screenshot
   c. Perform the action (click, type, scroll)
      - Playwright: playwright_click({ selector: "..." })
      - Playwright: playwright_fill({ selector: "...", value: "..." })
      - Playwright: playwright_scroll({ selector: "...", direction: "down" })
   d. Wait for the page to settle
   e. Take an "after" screenshot
   f. Note any discrepancies from expected behavior
```

### Phase 3 — Edge Case Testing

After the happy path, run through the edge case checklist in `resources/edge-cases.md`.
For each applicable edge case:
- Attempt the action
- Screenshot the result
- Log whether it passed or failed

### Phase 4 — Compile Evidence

Gather all evidence into a structured report:
- The caption script (expected behavior)
- Screenshots at each step (actual behavior)
- Edge case results

### Phase 5 — AI Review (Optional)

If an AI review API (e.g., Gemini) is configured, send the screenshots and captions
for automated analysis. Read `resources/gemini-review.md` for the integration approach.

The AI analyzes:
- Visual alignment (are elements properly positioned?)
- Content accuracy (do labels/values match expectations?)
- State consistency (do UI states match the action taken?)
- Accessibility issues (contrast, text size, touch targets)
- Missing feedback (loading states, error messages, confirmations)

### Phase 6 — Report

Present findings in this format:

```
## Visual QA Report — [App Name]
Date: [date]
Flows Tested: [count]
Edge Cases Checked: [count]

### Results Summary
PASS: [count]    FAIL: [count]    PARTIAL: [count]

### Findings

FINDING #1 [SEVERITY: Critical]
STEP: [which step in the flow]
EXPECTED: [what should have happened]
ACTUAL: [what actually happened]
SCREENSHOT: [reference to screenshot]
RECOMMENDATION: [how to fix]
```

## Multi-Perspective Testing

For large apps, divide testing responsibilities across focused sessions:

| Focus Area | Tests |
|---|---|
| **Happy Path** | Core user flows, CRUD operations |
| **Edge Cases** | Empty states, long text, permissions, error handling |
| **Visual Inspection** | Layout, alignment, responsive, accessibility |

Read `resources/team-testing.md` for structured test orchestration across these areas.

## Without Browser Automation Tools

If browser automation tools are not available, the skill can still generate:
- A structured test plan with the caption format
- An edge case checklist customized to the app
- A manual testing script the user can follow

The user would then record their own screen and provide screenshots for review.

