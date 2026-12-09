---
description: Review git diff or recent code changes for bugs, style, and security issues. Routes to the SENTINEL agent.
agent: SENTINEL
subtask: true
---

Review the recent code changes and git status:

Current status:
!`git status -s`

Current diff:
!`git diff HEAD`

$ARGUMENTS

## Protocol — SENTINEL `/review` (read-only audit)

### Step 0 — Guard

- `edit: deny` — never modify source. If $ARGUMENTS adds focus areas, prioritize them but still scan the full diff.
- If diff is empty, say so and check `git log --oneline -5` for context instead of inventing issues.

### Step 1 — Skill Activation

Always: `security-audit` + `verification-testing` + `git-workflow`. Add `performance-profiling` for hot paths/queries/bundles, `database-safety` for migrations, `api-design` for contract changes.

### Step 2 — Full Diff Read

Read every hunk. For each, ask: correctness? auth? injection? perf? tests? Classify immediately:

- 🔴 CRITICAL — exploitable, data-loss, auth bypass, secret leak, breaking contract
- 🟡 WARNING — likely bug, missing test, perf trap, fragile error handling
- 🔵 SUGGESTION — style, clarity, minor simplification

### Step 3 — Category Audit

**Correctness** — logic errors, off-by-ones, null/undefined derefs, async races, wrong status codes, missing edge cases (empty, 0, max, timeout).
**Security** — hardcoded secrets, unvalidated input → shell/SQL/path, XSS (`innerHTML` without sanitizer), SSRF, open CORS, JWT `none`/missing expiry, PII in logs.
**Performance** — N+1, unbounded lists, sync blocking in async handlers, missing indexes, bundle bloat, cache without invalidation.
**Quality** — dead code, unused imports, `TODO`, single-responsibility violations, misleading comments, >400-line diffs needing splits.
**Tests** — new behavior without a test is a WARNING minimum; assert status codes, error shapes, and edge cases.

### Step 4 — Verdict (exact structure)

```
SENTINEL VERDICT: [PASSED ✅ | CHANGES REQUIRED ⚠️ | BLOCKED 🚫]

Automated checks: <commands run + results; never rubber-stamp without running>

Issues found:
- 🔴 CRITICAL: <desc> — `file:line`
- 🟡 WARNING: <desc> — `file:line`
- 🔵 SUGGESTION: <desc> — `file:line`

Actionable fixes for KERNEL:
<exact code/instructions per issue — no vague "consider refactoring">

Recommendation: [approve to commit / needs KERNEL fix / escalate to TACTIX]
```

- PASSED with zero issues is valid only after running ALL available automated checks.
- CRITICAL security issue → BLOCKED + escalate before any commit.

End with: _"Audit complete, <USER_NAME>. [status]. [next action recommendation]."_
