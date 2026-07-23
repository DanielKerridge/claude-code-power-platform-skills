# Single-Agent Structured Planning

This describes the standard planning approach for GitHub Copilot, where one AI performs
all three roles sequentially to ensure thorough multi-perspective analysis.

## How It Works

The AI performs all three roles in sequence — Data Architect, UX Designer, and Skeptic —
to produce a well-rounded, self-reviewed plan before implementation begins.

## Workflow

### Step 1 — Requirements Gathering

Same as Phase 1 in the team workflow. Ask the user about personas, data, workflows.

### Step 2 — Data Architecture Pass

Put on the "Data Architect" hat. Read `resources/roles/data-architect.md` for the
output format and domain knowledge references.

Design the full schema: tables, columns, relationships, option sets.

### Step 3 — UX Design Pass

Put on the "UX Designer" hat. Read `resources/roles/ux-designer.md` for the
output format and domain knowledge references.

Design the full app structure: forms, views, sitemap, user flows.

### Step 4 — Skeptic Review Pass

Put on the "Skeptic" hat. Read `resources/roles/the-skeptic.md` for the full
review checklist.

Go through EVERY item on the checklist. Document findings. Revise the schema
and UX design to address Critical and High findings.

### Step 5 — Consolidation

Merge everything into the plan template from `resources/plan-template.md`.

Present to user for approval.

## Quality Notes

Single-agent planning produces good results. To maximize review quality:
- Be extra rigorous on the Skeptic pass — go through EVERY checklist item
- Ask the user to review the Skeptic findings themselves before finalizing
- For complex apps (5+ tables, multiple personas, approval workflows), consider
  breaking the planning session into multiple focused conversations, one per role

