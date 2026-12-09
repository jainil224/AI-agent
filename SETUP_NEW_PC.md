# Setup on a New PC (Windows) - OpenCode AI Agent Workflow Pack

This guide helps a new user install this agent workflow into OpenCode.

## 1) Prerequisites
- Windows 10/11
- OpenCode installed and working
- Git (recommended)

## 2) Where OpenCode config lives (typical)
OpenCode user config is usually here:
- `C:\Users\<YOU>\.config\opencode\`

You should see folders like:
- `agents\`
- `commands\`
- `skills\` (optional)

If your setup uses a different config location, use that instead.

## 3) Copy this workflow into OpenCode
1. Copy everything from this pack's `agents\` into:
   - `C:\Users\<YOU>\.config\opencode\agents\`
2. Copy everything from this pack's `commands\` into:
   - `C:\Users\<YOU>\.config\opencode\commands\`

## 4) Replace placeholders (important)
Open the agent files and replace these placeholders with your real values:
- `<PROJECT_ROOT>` -> your project folder (example: `D:\my-project`)
- `<OPENCODE_CONFIG>` -> your OpenCode config folder (example: `C:\Users\<YOU>\.config\opencode`)
- `<USER_NAME>` -> your name

Tip: use VS Code "Find in Files" across the `agents` folder.

## 5) (Optional) Create memory folder
Some agents expect a memory folder. Create:
- `C:\Users\<YOU>\.config\opencode\memory\project\`

You can add starter files later (`PROJECT_MAP.md`, `DECISIONS.md`, etc.).

## 6) Restart and verify
1. Restart OpenCode.
2. Open your project folder.
3. Confirm the agents appear (agent picker / Tab cycling depending on your OpenCode setup).
4. Run a command like `/plan` or ask the Orchestrator to plan a small task.

## 7) Safety notes
- Keep `PLANNER`, `QA_REVIEWER`, `SEO_OPTIMIZER` read-only for source code.
- Let `BUILDER` be the only agent that edits project source files.
- Never store secrets/API keys in agent or memory files.

## 8) Troubleshooting
- Agent not visible: confirm file is in `agents\` and has `.md` extension.
- Wrong paths in responses: placeholders were not replaced.
- Command not found: confirm command file is in `commands\`.
