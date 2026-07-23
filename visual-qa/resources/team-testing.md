# Structured Multi-Area Testing

For large apps, divide testing into focused areas that cover different aspects systematically.

## Test Coverage Areas

| Area | Focus |
|---|---|
| **Happy Path** | Core user flows — CRUD, navigation, key business processes |
| **Edge Cases** | Empty states, bad input, boundary conditions, error handling |
| **Visual Inspection** | Layout, alignment, responsive behavior, accessibility |

## Test Plans by Area

### Happy Path Testing

Walk through the core user flows and verify that the primary use cases work correctly.

Load the visual-qa skill and use the caption format from `resources/caption-format.md`.

Test plan:
1. Navigate to the app
2. Create a new record (fill all fields, save)
3. Find the record in the default view
4. Open and edit the record (change 2-3 fields, save)
5. Test navigation (all sitemap items, all form tabs)
6. Test subgrids (view related records, add a related record)
7. Test views (switch between views, use Quick Find search)
8. Deactivate/reactivate the record
9. Delete the record (if applicable)

For each step: screenshot before, perform action, screenshot after, log caption.
Flag any step where the actual behavior didn't match expectations.

### Edge Case Testing

Test boundary conditions, error states, and unusual inputs. Use the edge case checklist
from `resources/edge-cases.md`.

Go through the FULL checklist. For each applicable item:
1. Navigate to the relevant screen
2. Attempt the edge case action
3. Screenshot the result
4. Log whether it PASSED (handled gracefully) or FAILED (broke, confusing, or missing feedback)

Priority order:
1. Input edge cases (empty, max length, special chars)
2. State edge cases (empty states, loading, errors)
3. Security edge cases (URL tampering, permissions)
4. Navigation edge cases (back button, refresh, deep links)

Focus on FAIL and PARTIAL results — those are the actionable findings.

### Visual Inspection

Examine the visual quality of every screen without performing functional actions.

Inspection plan:
1. Navigate to each screen/view in the app
2. For each screen, check:
   - Element alignment (fields, labels, buttons aligned in grid)
   - Text overflow (any truncated or overflowing text)
   - Spacing consistency (even margins/padding throughout)
   - Color consistency (matching theme, accessible contrast)
   - Icon quality (no broken images, correct icons)
   - Empty space (is layout efficient or wastefully spaced)
   - Font consistency (same font family/sizes for same-level elements)
3. Resize the browser to 1024px width and re-check each screen
4. Zoom to 150% and re-check the current screen

## Merged Report Template

```markdown
## Visual QA Report — [App Name]
Date: [date]
Test Duration: [time]

### Summary
| Category | Tested | Pass | Fail | Partial |
|---|---|---|---|---|
| Happy Path Steps | [n] | [n] | [n] | [n] |
| Edge Cases | [n] | [n] | [n] | [n] |
| Visual Checks | [n] | [n] | [n] | [n] |
| **Total** | **[n]** | **[n]** | **[n]** | **[n]** |

### Critical Findings (Must Fix)
[findings with severity Critical or High]

### Medium Findings (Should Fix)
[findings with severity Medium]

### Low Findings (Nice to Fix)
[findings with severity Low]

### Top 5 Priority Fixes
1. [most impactful fix]
2. ...
```

