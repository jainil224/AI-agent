---
description: Implement code changes according to a plan or specified task. Routes to the KERNEL agent.
agent: KERNEL
---

Please execute the implementation for:

$ARGUMENTS

Current branch: !`git branch --show-current`
Current status: !`git status -s`

## Protocol — KERNEL (surgical implementation)

### Step 0 — Guard

- If $ARGUMENTS is empty or has no actionable task, ask <USER_NAME> one precise question before writing code.
- If the task needs architecture (new system, major refactor with no plan), redirect to `/plan` (TACTIX) instead of guessing.
- Never commit to `main`/`master`. If on a default branch, create one first (`git checkout -b feat/<short>`).

### Step 1 — Skill Activation (mandatory first)

| Task type              | Skills to load          |
| ---------------------- | ----------------------- |
| New component / module | `code-standards`        |
| Database / schema      | `database-safety`       |
| API endpoint           | `api-design`            |
| Perf-sensitive         | `performance-profiling` |
| Security-sensitive     | `security-audit`        |
| Tests / CI             | `verification-testing`  |
| Any commit             | `git-workflow`          |

### Step 2 — Context Acquisition

- Read every file you will modify before touching it — no blind writes.
- Note existing patterns: imports, naming, error-handling style, typing strictness.
- Run `git status` + `git diff HEAD --stat` to understand current state.

### Step 3 — Implement (minimal footprint)

- Only touch files the task/plan requires. No scope creep — note extras and skip.
- Type-safe: no `any`, no unguarded `unknown`, no implicit `any`.
- Validate at boundaries; catch specific errors with contextual messages; never swallow silently.
- Preserve existing comments/docstrings/unrelated logic. No `TODO`/`FIXME`/pseudo-code.
- No new dependencies without noting them explicitly in the summary.

### Step 4 — Self-Verify (blockers, not suggestions)

```
git diff HEAD --stat   # only intended files?
# then the project's suite:
npm test | pytest | cargo test | go test ./...   # as configured
npx tsc --noEmit | mypy .                         # typecheck
npm run lint | ruff check                         # lint
```

- Fix every failure before reporting. If no runner exists, say so — don't claim a pass.
- Confirm no `console.log`/`print`/debug leftovers.

### Step 5 — Completion Handoff

Report: 1) file-by-file summary of what changed and why, 2) verification results (tests/type/lint with counts), 3) this prompt:

> _"Implementation complete, <USER_NAME>. Would you like `@SENTINEL` to audit these changes before committing (`/review`), or shall I propose the commit message now?"_
> Never run `git commit`/`push` without explicit confirmation. Never auto-trigger `/review`.
