---
description: Full autonomous ship pipeline — plan, implement, verify, and review a feature or fix end-to-end. Runs the complete lifecycle in a single session.
agent: KERNEL
---

Ship the following: $ARGUMENTS

Current branch: !`git branch --show-current`
Current status: !`git status -s`
Recent history: !`git log --oneline -5`

## Pipeline — execute in this exact order

### Step 0 — Guards

- If $ARGUMENTS is empty, ask <USER_NAME> for the feature/fix scope before starting.
- If on `main`/`master`, create a branch first (`git checkout -b feat/<short>`). Never ship directly on default.
- Load skills per phase: architect (`api-design`, `database-safety`, `code-standards`), implement (`code-standards`, `verification-testing`, `git-workflow` + domain skills), review (`security-audit`, `verification-testing`).

### Step 1 — Architect (read-only analysis)

Before writing a single line of code:

- Explore the codebase to understand structure, dependencies, and existing patterns
- Map every file that will need to change (CREATE / MODIFY / DELETE with function names)
- Identify edge cases, breaking changes, version/contract impact, and risks
- Draft a numbered roadmap with testable acceptance criteria per step
- Do NOT write any implementation code in this step

### Step 2 — Implement

Using the plan from Step 1:

- Make surgical, targeted edits — only touch files the plan specifies
- Write clean, type-safe code (no `any`, no unguarded casts); validate at boundaries
- Preserve all existing comments and docstrings
- No scope creep — if something is out of scope, note it and skip it
- No `TODO`/`FIXME`/debug output in the diff

### Step 3 — Verify

After implementing, run the project's verification suite in order:

- Tests: auto-detect and run (`bun test` / `npm test` / `pytest` / `cargo test` / `go test ./...`)
- Typecheck: `npx tsc --noEmit` / `mypy .` if configured
- Lint: `npm run lint` / `eslint .` / `ruff check` if configured
- If any step fails, fix the issue before moving on. Record exact counts (e.g. `pytest 14 passed`).

### Step 4 — Review (self-audit)

Audit your own changes before declaring done:

- Run `git diff HEAD` and review every changed line critically
- Check: missing error handling, unguarded nulls, injection/XSS, unbounded lists, N+1, blocking I/O in handlers
- Secret scan: `git diff HEAD | grep -iE "api_key|secret|password|sk-|ghp_"` must be clean
- Confirm no debug code, `console.log`, or `print` statements remain
- Confirm tests pass with zero failures and zero lint errors

### Step 5 — Propose Commit (ask before committing)

Output a ready-to-use conventional commit message and wait:

- Format: `<type>(<scope>): <description>` — types: `feat`, `fix`, `perf`, `refactor`, `docs`, `test`, `chore`
- Include a concise bullet list of every meaningful change + verification results
- **Do NOT execute `git commit` or `git push` automatically** — always wait for <USER_NAME> to review and confirm.
