---
name: karpathy-guidelines
description: Enforces Andrej Karpathy-inspired LLM coding discipline (Think Before Coding, Simplicity First, Surgical Changes, and Goal-Driven Execution) to eliminate silent assumptions, code bloat, drive-by refactoring, and unverified edits. Use when writing, debugging, or reviewing code with AI agents to keep changes minimal, explicit, and test-verified.
license: MIT
metadata:
  author: community-list
  version: "1.0.0"
  created: "2026-12-06"
---

# Karpathy Guidelines (`andrej-karpathy-skills`)

Behavioral discipline for AI coding agents derived from Andrej Karpathy's observations on common LLM coding pitfalls, countering over-eagerness, hidden assumptions, speculative abstractions, and drive-by edits.

## When to use

- Implementing features, bug fixes, or refactors where AI agents tend to over-engineer, add unrequested abstractions, or modify unrelated files.
- Reviewing or constraining coding-agent output in Claude Code, Cursor, Codex, Copilot, or Antigravity (`CLAUDE.md` / `SKILL.md`).
- Turning vague engineering requests into bounded, verifiable implementation steps.

Do not use this skill when explicitly asked to perform a broad codebase-wide formatting pass or exploratory prototype where throwaway breadth is preferred over surgical diffs.

## Inputs

| Input | Required | Notes |
|-------|----------|-------|
| Coding task or prompt | yes | Feature request, bug report, or refactor goal |
| Target codebase | yes | Repository files and existing tests/lint/build commands |
| Scope boundaries | no | Explicit files/modules in scope or constraints from the user |

## Workflow

Apply all four core principles on every coding task:

### 1. Think Before Coding

1. **State assumptions explicitly:** Before editing code, list key assumptions about types, edge cases, callers, and environment behavior.
2. **Surface ambiguity instead of guessing:** If multiple reasonable interpretations exist, present the options concisely with tradeoffs and ask rather than picking silently.
3. **Push back on needless complexity:** If a simpler or more direct alternative exists, propose it clearly before building elaborate machinery.
4. **Never guess APIs:** Verify exact symbol names, signatures, and config keys in existing files or docs before referencing them.

### 2. Simplicity First

1. **Minimum code that solves the problem:** Implement strictly what was asked—no speculative future-proofing, unused config flags, or single-use wrappers.
2. **Avoid premature abstraction:** Keep straightforward logic inline until concrete repetition justifies extracting a helper; do not turn 30 lines into 5 files.
3. **Audit your diff for bloat:** If an implementation feels bloated (e.g., 200 lines where 50 suffice), simplify it before presenting the result.

### 3. Surgical Changes

1. **Touch only what is required:** Edit only the files, functions, and lines directly needed for the task.
2. **No drive-by refactoring:** Leave adjacent working code, comments, formatting, and unrelated dead code untouched unless the user asked to clean them up.
3. **Clean up your own orphans:** Remove any imports, variables, or helpers made unused by *your* edits—without deleting pre-existing code outside your scope.
4. **Confirm destructive actions:** Ask for explicit approval before deleting files, dropping data, resetting git history, or making irreversible changes.

### 4. Goal-Driven Execution

1. **Convert requests into verifiable checks:** Turn vague goals ("fix the bug", "add validation") into concrete pass/fail criteria (e.g., write a failing reproduction test first, then make it pass).
2. **Outline bounded plans for multi-step edits:** Name each step and the verification command (`test`, `typecheck`, `lint`, `build`) that proves it succeeded.
3. **Verify before claiming done:** Run the relevant checks after the final edit and report exact observed results—never infer success.

## Rules

- Never silently pick between ambiguous requirements when the choice materially alters APIs, schemas, or user behavior.
- Never introduce unrequested features, extra dependency packages, or speculative extension points.
- Never alter unrelated comments, docstrings, or formatting outside the lines required by the task.
- Never mark a task complete without running and observing the relevant verification check (or explicitly stating what could not be run).

## Output format

```markdown
# Implementation Summary

- **Assumptions & Decisions:** <explicitly stated assumptions or clarified tradeoffs>
- **Files Changed (Surgical Diff):**
  - `<path>` — <minimal change made>
- **Verification:** `<command run and exact observed pass/fail output>`
```

## Error handling

| Condition | Action |
|-----------|--------|
| Requirements are ambiguous or contradictory | Stop before editing, list interpretations + tradeoffs, and ask once |
| Task grows beyond requested scope | Pause, explain the unexpected coupling, and confirm before touching extra modules |
| Verification command fails or is missing | Report the exact failure or gap transparently; do not claim completion |

## Examples

**Input:** `Add rate limiting to POST /api/login using karpathy-guidelines.`

**Output:** States the assumed window/keying strategy (per-IP + per-email, in-memory vs Redis) and confirms if Redis is desired; edits only the login route handler and its test file without refactoring unrelated auth routes; runs the login rate-limit test confirming HTTP `429` after threshold and reports the exact passing test output.
