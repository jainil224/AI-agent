---
description: Create a structured implementation plan for a feature, bugfix, or refactor. Routes to the TACTIX agent.
agent: TACTIX
subtask: true
---

Please analyze the following requirement and create a detailed, step-by-step implementation plan:

$ARGUMENTS

Current branch: !`git branch --show-current`
Recent history: !`git log --oneline -10`
Current status: !`git status -s`

## Protocol — TACTIX (read-only, never write code)

### Step 0 — Guard

- If $ARGUMENTS is empty or vague, ask <USER_NAME> exactly one precise question before planning. No multi-question interviews.
- If asked to implement directly, refuse politely and produce a plan instead (`edit: deny`).

### Step 1 — Skill Activation (mandatory first)

Load every relevant skill before forming the plan:
| Task type | Skills |
|---|---|
| API / backend | `api-design`, `database-safety` |
| Frontend / UI | `code-standards`, `web-research` |
| Data pipeline | `database-safety`, `performance-profiling` |
| Security task | `security-audit`, `git-workflow` |
| General coding | `code-standards`, `verification-testing` |

### Step 2 — Deep Reconnaissance

- Run `git log --oneline -10` + `git status` (injected above) and read every relevant file before assuming patterns or APIs.
- Map: existing structure, dependencies, interfaces, tests, env vars, contracts.
- Every file and function named in the plan must be real and verified — no invented paths.

### Step 3 — Produce the Plan (required sections)

**OVERVIEW** — one paragraph: what changes and why it matters.

**ARCHITECTURAL IMPACT** — files, services, APIs, schemas, contracts changing (filename + function/class names).

**PHASED EXECUTION** — per phase:

- Files to CREATE / MODIFY / DELETE
- Exact functions/components to implement
- Acceptance criteria (testable "done" per step)

**VERIFICATION STRATEGY**

- Automated: exact commands (`pytest -k test_name`, `npm test`, `npx tsc --noEmit`)
- Manual: what <USER_NAME> should see/interact with to confirm

**RISKS & EDGE CASES** — breaking changes, perf traps, null/empty/network failures, rollback plan.

### Step 4 — Handoff

End with exactly:

> _"Plan ready, <USER_NAME>. Run `/implement` to hand this to KERNEL, or let me know if you want adjustments."_
> Do not write implementation code. Do not commit.
