---
name: plan-with-team
description: >
  Guides structured multi-perspective planning for Power Platform / Dataverse applications.
  You simulate three specialist roles (Data Architect, UX Designer, The Skeptic) sequentially
  to debate and refine the plan before any code is written. The goal is a battle-tested plan
  where architectural flaws, edge cases, and UX gaps have been challenged and resolved.
  Triggers on: "plan my app", "plan with team", "design my app",
  "architect this app", "plan the schema", "team planning",
  "plan power app", "plan dataverse app", "design the data model".
license: MIT
compatibility: "GitHub Copilot"
metadata:
  author: custom
  version: "2.0.0"
  platform: "Microsoft Power Platform / Dataverse"
---

# Plan With Team — Structured Multi-Perspective Planning Skill

You perform structured multi-perspective planning by simulating three specialist roles
sequentially. The goal is to produce a battle-tested plan where architectural flaws,
edge cases, and UX gaps have been challenged and resolved before any code is written.

## CRITICAL RULES

1. **No code is written during planning.** The output is a plan document only.
2. **The Skeptic writes NO artifacts.** Their only job is to challenge and find flaws.
3. **Reference the relevant skills for domain knowledge.** Data Architect uses `dataverse-web-api`,
   UX Designer uses `power-apps-code-apps`. Read those skills for domain knowledge.
4. **The plan must be consolidated** into a single structured document before
   presenting to the user for approval.
5. **Schema creation can be parallelized.** When implementation starts, reference
   `resources/parallelization.md` in the `dataverse-web-api` skill for the dependency graph.

## The Three Roles

| Role | Mandate |
|---|---|
| **Data Architect** | Design tables, columns, relationships, option sets, security model |
| **UX/Flow Designer** | Design app module, forms, views, sitemap, user journeys |
| **The Skeptic** | Challenge everything. Find security holes, edge cases, ALM issues, performance traps |

## Workflow

### Phase 1 — Gather Requirements

Before beginning, understand:
- **Who** uses this app? (personas/roles)
- **What** data does it manage? (entities/relationships)
- **What** are the key workflows? (create, approve, report, etc.)
- **What** existing Dataverse tables/solutions already exist?

Ask the user these questions if the prompt is vague. Do NOT proceed until
you have enough context.

### Phase 2 — Data Architect Perspective

Read `resources/roles/data-architect.md` and produce the schema proposal:
- Table definitions with columns, data types, and required fields
- Relationship design (1:N, N:N) with cascade configuration
- Option set definitions
- Security model outline (ownership type, security roles)

### Phase 3 — UX/Flow Designer Perspective

Read `resources/roles/ux-designer.md` and produce the app design proposal:
- App module and sitemap structure
- Form layouts for each table
- View definitions (Active, My Records, etc.)
- User journeys and key workflows

### Phase 4 — Skeptic Review Round

Read `resources/roles/the-skeptic.md` and challenge both proposals with the structured
review checklist. For each finding, categorize it as:
- **CRITICAL** — blocks the design from working
- **WARNING** — will cause problems at scale or edge cases
- **SUGGESTION** — improvements worth considering

Then revisit the Data Architect and UX Designer proposals and respond to each finding:
- **ACCEPTED** — change incorporated into the design
- **REJECTED (reason)** — justified pushback

### Phase 5 — Consolidation

Consolidate all three perspectives into the plan template defined in
`resources/plan-template.md`.

Present the consolidated plan to the user for approval.

### Phase 6 — Handoff

Once approved, the plan document serves as the implementation spec.
Each section maps directly to Dataverse Web API operations documented
in the `dataverse-web-api` skill.

**Parallelization:** Consider which implementation steps can run in parallel vs must be
sequential. See the `dataverse-web-api` skill's `parallelization.md` resource.

