# OpenCode AI Agent Workflow Pack (Project-Agnostic)

This folder is a portable copy of a reusable multi-agent OpenCode workflow (Planner / Builder / Analyzer / QA / SEO / Orchestrator). It is based on a real workflow but **project-specific names/paths have been generalized** (no the original project names).

## What is inside
- gents/ - agent role prompts (OpenCode agent markdown files)
  - ORCHESTRATOR.md - routes work, coordinates specialists, enforces validation/reporting
  - PLANNER.md - read-only planner/architect; produces implementation blueprints
  - BUILDER.md - implementation agent (the only one that should edit code)
  - ANALYZER.md - analyzes external code/input and produces integration briefs
  - QA_REVIEWER.md - independent QA/browser verification (read-only on source)
  - SEO_OPTIMIZER.md - technical SEO audit/verification (read-only on source)
- commands/ - reusable slash-command prompts (/plan, /implement, /review, etc.)
- docs/ - place for project notes (empty starter)
- README.md - this file
- SETUP_NEW_PC.md - step-by-step setup for a new Windows PC

## How to use (quick)
1. Copy the gents/ and commands/ files into your OpenCode config folder on the target PC.
2. Update placeholders inside agent files: <PROJECT_ROOT>, <OPENCODE_CONFIG>, <USER_NAME>.
3. Restart OpenCode and select the agent (or use commands).

See SETUP_NEW_PC.md for exact Windows paths and checklist.
