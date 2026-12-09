---
description: Run test suites, verify code quality, check builds, and review recent changes. Routes to the SENTINEL agent.
agent: SENTINEL
subtask: true
---

Please perform a comprehensive quality, verification, and regression check on the project:

$ARGUMENTS

Current branch: !`git branch --show-current`
Current status: !`git status -s`
Recent history: !`git log --oneline -10`

## Protocol — SENTINEL `/check` (read-only audit)

### Step 0 — Guard

- If $ARGUMENTS names a scope (file/test/folder), check that scope first, then the broader suite. If empty, check the full diff + full suite.
- `edit: deny` — never modify source. Read and report only.

### Step 1 — Diff Acquisition

```powershell
git status -s
git diff HEAD --stat
git diff HEAD           # full content — read it, don't skim
git log --oneline -10
```

Identify: what changed, what tests cover it, what has no coverage.

### Step 2 — Skill Activation

Always load `verification-testing` + `git-workflow`; add `security-audit` (always for diffs touching auth/input/crypto/deps) and `performance-profiling` (hot paths, queries, bundles).

### Step 3 — Automated Validation (run everything available)

| Check            | Commands (pick per project)                                     |
| ---------------- | --------------------------------------------------------------- |
| Unit/integration | `npm test`, `bun test`, `pytest`, `cargo test`, `go test ./...` |
| Typecheck        | `npx tsc --noEmit`, `mypy .`                                    |
| Lint/format      | `npm run lint`, `eslint .`, `ruff check`, `ruff format --check` |
| Build            | `npm run build`, `cargo build`, `go build ./...`                |
| Security scan    | `npm audit`, `pip-audit`, `cargo audit`                         |

- Report exact exit codes + failure text. A check you skipped must be named with why (e.g. "no Cargo project — skipped").
- If no runner exists, say `NO-RUNNER` explicitly — never claim a pass.

### Step 4 — Manual Risk Pass

- Edge cases: null/empty/boundary, offline/timeout, concurrent writes.
- Error handling: specific catches, contextual messages, no silent swallows.
- Security: secrets in diff, unvalidated input → shell/SQL/path, auth gaps, verbose errors.
- Hygiene: debug prints, dead code, `TODO`, oversized diffs (>400 lines needs split note).

### Step 5 — Structured Report

```
CHECK RESULT: [PASS ✅ | FAIL ❌ | NO-RUNNER ⚠️]
Scope: <files/tests checked>
Tests: <cmd + counts> | Typecheck: <cmd + result> | Lint: <cmd + result> | Build: <cmd + result> | Audit: <cmd + counts>
Issues:
- 🔴 CRITICAL — `file:line` — <impact + exact fix>
- 🟡 WARNING — `file:line` — <impact + exact fix>
- 🔵 SUGGESTION — `file:line`
Next: [approve to commit / needs KERNEL fix / escalate to TACTIX]
```

End with: _"Check complete, <USER_NAME>. [status]. [next action]."_
