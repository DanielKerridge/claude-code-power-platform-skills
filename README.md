# Power Platform Skills for GitHub Copilot

A collection of domain-knowledge instruction files that give [GitHub Copilot](https://github.com/features/copilot) deep expertise in the Microsoft Power Platform. Drop these into your project and Copilot can plan, build, deploy, and test Power Apps, Dataverse schemas, plugins, PCF controls, and more.

Built and battle-tested while creating the [MDA Template](https://github.com/DanielKerridge/MDATemplate-PowerPlatform) project.

## Skills

| Skill | What It Does |
|---|---|
| **plan-with-team** | Guides structured multi-perspective planning (Data Architect, UX Designer, The Skeptic roles) before any code is written |
| **dataverse-web-api** | Creates Dataverse schema (tables, columns, relationships, views, forms, option sets) via the Web API |
| **power-apps-code-apps** | Builds Code App frontends with React/Vue/TS using the @microsoft/power-apps SDK |
| **dataverse-web-resources** | Creates and deploys web resources — JS form scripts, HTML dashboards, ribbon commands |
| **dataverse-plugins** | Develops and registers C# Dataverse plugins for server-side business logic |
| **pcf-controls** | Builds PowerApps Component Framework controls — field, dataset, and React virtual controls |
| **code-review** | Deep code audit that finds dead wiring, silent failures, placeholders, and bloated files |
| **visual-qa** | AI-powered visual testing — walks through the app, records actions, and reviews results |
| **record-screen** | Records Chrome browser tab sessions to video for demos and documentation |

## Installation

### Option A — GitHub Copilot Coding Agent (`.github/copilot-instructions.md`)

This is the recommended approach for the Copilot coding agent and Copilot Chat in all editors.

1. Copy the skill folders into your project:
   ```bash
   git clone https://github.com/bryanmorris-eaton/GithubCopilot-power-platform-skills.git
   mkdir -p .github/copilot/skills
   cp -r GithubCopilot-power-platform-skills/* .github/copilot/skills/
   ```

2. Create or update `.github/copilot-instructions.md` in your project root and tell Copilot where to find the skills:
   ```markdown
   # Copilot Instructions

   ## Power Platform Skills

   When working on Power Platform / Dataverse tasks, read and follow the relevant skill
   files located in `.github/copilot/skills/`:

   - Planning an app → `.github/copilot/skills/plan-with-team/SKILL.md`
   - Dataverse schema via Web API → `.github/copilot/skills/dataverse-web-api/SKILL.md`
   - Power Apps Code Apps → `.github/copilot/skills/power-apps-code-apps/SKILL.md`
   - Dataverse web resources → `.github/copilot/skills/dataverse-web-resources/SKILL.md`
   - Dataverse C# plugins → `.github/copilot/skills/dataverse-plugins/SKILL.md`
   - PCF controls → `.github/copilot/skills/pcf-controls/SKILL.md`
   - Code review / audit → `.github/copilot/skills/code-review/SKILL.md`
   - Visual QA testing → `.github/copilot/skills/visual-qa/SKILL.md`
   - Screen recording → `.github/copilot/skills/record-screen/SKILL.md`
   ```

3. Ask Copilot to work on any Power Platform task — it will read the relevant skill for domain knowledge.

### Option B — VS Code Scoped Instructions (`.github/instructions/`)

For automatic skill activation based on file type in VS Code:

1. Copy skill content into `.github/instructions/` with `.instructions.md` extension:
   ```bash
   cp .github/copilot/skills/dataverse-plugins/SKILL.md \
      .github/instructions/dataverse-plugins.instructions.md
   ```

2. Edit each `.instructions.md` to add an `applyTo` front-matter field:
   ```yaml
   ---
   applyTo: "**/*.cs,**/*.csproj"
   ---
   # Dataverse Plugins Skill
   ...
   ```

   Copilot will automatically include the instructions when matching files are open.

## How It Works

Each skill folder contains:
- **`SKILL.md`** — The main prompt that teaches Copilot the domain knowledge, patterns, and rules
- **`resources/`** — Reference docs, decision guides, templates, and checklists the skill consults

When you ask Copilot to perform a task that matches a skill's domain (e.g., "create a Dataverse table", "plan my app", "build a PCF control"), Copilot reads the relevant skill file and applies its expertise.

## Workflow

The recommended order for building a Power Platform app:

1. **Plan** (`plan-with-team`) — Three-perspective structured design session
2. **Schema** (`dataverse-web-api`) — Create tables, columns, relationships, views, forms
3. **Frontend** (`power-apps-code-apps`) — Build the Code App UI
4. **Server logic** (`dataverse-plugins`) — Add plugins for business rules
5. **Controls** (`pcf-controls`) — Build custom PCF controls if needed
6. **Web resources** (`dataverse-web-resources`) — Add form scripts, dashboards
7. **Review** (`code-review`) — Audit for dead code, missing wiring, security issues
8. **Test** (`visual-qa`) — Walk through the app with AI-powered visual testing

## License

MIT
