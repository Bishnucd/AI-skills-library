---
name: coderabbit-cli-code-review
description: Runs local AI-powered code reviews and verification checks from the terminal using CodeRabbit CLI (`coderabbit review --agent`) and `.coderabbit.yaml` / `CLAUDE.md` rules. Use when reviewing staged, unstaged, or branch diffs for bugs, race conditions, or security issues before committing or opening a pull request.
license: MIT
metadata:
  author: community-list
  version: "1.0.0"
  created: "2026-12-06"
---

# CodeRabbit CLI Code Review

Integrates **CodeRabbit CLI** (`coderabbit review`) into local development and AI coding agent loops so staged, unstaged, or branch changes are reviewed for logic bugs, race conditions, security issues, and style violations before a PR is ever opened.

## When to use

- Reviewing uncommitted changes, staged diffs, or feature branch commits locally with CodeRabbit CLI before pushing or opening a PR.
- Feeding machine-readable CodeRabbit findings (`--agent`) back into an AI coding assistant (Claude Code, Cursor, Gemini CLI, Codex) to fix issues iteratively.
- Checking changes against repository-specific instructions (`CLAUDE.md`, `.cursorrules`, or `.coderabbit.yaml`).

Do not use this skill when CodeRabbit CLI is not installed/authenticated and no local fallback review is desired, or to blindly auto-apply every suggested refactor without verifying tests.

## Inputs

| Input | Required | Notes |
|-------|----------|-------|
| Target repository | yes | Git repository with staged, unstaged, or branch changes |
| Review scope | no | `uncommitted` (working tree), `committed` vs `--base <branch>`, or `all` |
| Context config | no | Optional path to `CLAUDE.md`, `AGENTS.md`, or `.coderabbit.yaml` |
| Output mode | no | `--agent` (structured for agents, default in agent workflows) or `--plain` (human text) |

## Workflow

### 1. Verify CLI installation and authentication

Check that `coderabbit` is installed and authenticated before running a review:

```bash
coderabbit --version
coderabbit auth status
```

If missing, guide the user to install via official CodeRabbit CLI instructions (`https://docs.coderabbit.ai/cli`) and run `coderabbit auth login`. Never store or print auth tokens.

### 2. Run a scoped CodeRabbit review

Choose the narrowest scope matching the current work, passing `--agent` for concise structured output and `-c` when project guidelines exist:

```bash
# Review uncommitted (staged + unstaged) changes in agent mode
coderabbit review --agent --type uncommitted

# Review changes relative to main with project instructions
coderabbit review --agent --base main -c CLAUDE.md
```

(Use `--plain` when producing human-readable terminal output outside an agent loop.)

### 3. Triage findings by severity and validity

Group returned CodeRabbit findings before editing code:

1. **Critical / Security / Race Conditions:** Validate immediately (e.g., auth bypasses, SQLi/XSS, leaked secrets, missing `await`, race conditions).
2. **Logic Bugs & Edge Cases:** Check null/empty handling, off-by-one errors, error propagation, and resource cleanup.
3. **Style / Nitpicks:** Apply only if consistent with repository conventions; skip subjective rewrites that add diff noise.

Verify every reported issue in the actual file before changing code—never apply a blind fix based on a line snippet alone.

### 4. Apply fixes, re-test, and re-run review

1. Apply targeted fixes for confirmed findings.
2. Run the project's test suite, linter, and typechecker to confirm zero regressions.
3. Re-run `coderabbit review --agent` on the updated diff to confirm all critical/high findings are resolved.

## Rules

- Always verify `coderabbit auth status` before assuming CLI execution will succeed; if unauthenticated, stop and ask the user to log in.
- Read surrounding code before accepting any CodeRabbit suggestion—false positives or unnecessary refactors should be triaged, not blindly applied.
- Never paste credentials, `.env` secrets, or private tokens into review config files or reports.
- Always run local tests/builds after applying review fixes and before declaring a branch ready to push.

## Output format

```markdown
# CodeRabbit Review Summary

- **Scope:** `<uncommitted | base <branch>>`
- **Context File:** `<CLAUDE.md / .coderabbit.yaml / none>`

## Actionable Findings
| Severity | File & Line | Issue | Status | Resolution |
|----------|-------------|-------|--------|------------|

## Dismissed / Nitpicks
- `<file:line>` — <reason skipped>

## Verification
- Tests / lint / build result after fixes
```

## Error handling

| Condition | Action |
|-----------|--------|
| `coderabbit` command not found | Provide official install steps (`docs.coderabbit.ai/cli`) and fall back to manual diff review if requested |
| CLI not authenticated (`coderabbit auth`) | Ask user to run `coderabbit auth login` interactively; never ask user to paste credentials in chat |
| Diff is empty | Confirm target `--base` branch or `--type uncommitted` flag with `git status` |
| Review times out on massive diff | Narrow scope by committing/splitting changes or reviewing against the immediate base branch |

## Examples

**Input:** `Run coderabbit-cli-code-review on our uncommitted changes before committing.`

**Output:** Runs `coderabbit review --agent --type uncommitted -c CLAUDE.md`, triages 1 High finding (unvalidated webhook signature) and 1 Medium finding (missing `try/catch` around JSON parse), applies both fixes, verifies `npm test` passes, and re-runs `coderabbit review --agent` showing zero remaining High/Medium issues.
