---
name: ralph-loop-autonomous-iteration
description: Runs the Ralph Loop (Ralph Wiggum Loop) autonomous coding pattern by executing one task per fresh agent context window from a structured prd.json backlog, running tests, updating progress.txt, and committing until all tasks pass or max iterations is reached. Use when automating multi-task backlogs in a clean-context bash or hook loop.
license: MIT
metadata:
  author: community-list
  version: "1.0.0"
  created: "2026-12-06"
---

# Ralph Loop Autonomous Iteration

Implements Geoffrey Huntley's **Ralph Wiggum Loop** (`ralph-loop`): an external loop that spawns a fresh AI agent session for each single story in a task backlog (`prd.json`), verifies tests and typechecks, records learnings in `progress.txt`, commits atomically, and stops only on a verified completion signal or safety iteration cap.

## When to use

- Implementing a backlog of small, well-scoped user stories (`prd.json`) autonomously without accumulating context bloat across dozens of tasks.
- Running overnight or unattended coding loops with Claude Code, Codex, or Amp using a `max-iterations` safety ceiling.
- Converting a PRD into machine-trackable atomic stories (`passes: false -> true`) with persistent cross-iteration memory (`progress.txt` + Git history).

Do not use this skill on vague, untested requirements without automated pass/fail checks (`test`, `typecheck`, `lint`), or without a strict `MAX_ITERATIONS` cap.

## Inputs

| Input | Required | Notes |
|-------|----------|-------|
| `prd.json` (task list) | yes | Ordered stories with `id`, `title`, `acceptanceCriteria`, `priority`, and `passes: boolean` |
| Verification commands | yes | Project test, lint, and typecheck commands that must pass before marking a story complete |
| `MAX_ITERATIONS` | yes | Hard upper bound on loop iterations (e.g., `10`–`25`) to prevent infinite token spend |
| `progress.txt` | no | Append-only log of conventions, gotchas, and completed story notes across iterations |

## Workflow

### 1. Prepare a clean `prd.json` backlog

Break the feature or PRD into small, independent stories sized to fit comfortably within a single fresh context window:

```json
{
  "branchName": "ralph/feature-name",
  "userStories": [
    {
      "id": "US-001",
      "title": "Add user schema migration",
      "acceptanceCriteria": ["Migration applies cleanly", "Typecheck passes"],
      "priority": 1,
      "passes": false
    }
  ]
}
```

Create or reset `progress.txt` and ensure you are on the target feature branch (never run unattended loops directly on `main`).

### 2. Configure the fresh-context loop script

Each iteration launches a fresh CLI session so context resets cleanly every turn while `prd.json`, `progress.txt`, and `git log` carry state forward:

```bash
#!/usr/bin/env bash
set -euo pipefail

MAX_ITERATIONS="${1:-10}"
for i in $(seq 1 "$MAX_ITERATIONS"); do
  echo "=== Ralph Iteration $i / $MAX_ITERATIONS ==="
  OUTPUT=$(cat PROMPT.md | claude -p --dangerously-skip-permissions 2>&1 | tee /dev/stderr) || true
  if echo "$OUTPUT" | grep -q "<promise>COMPLETE</promise>"; then
    echo "All stories complete at iteration $i."
    exit 0
  fi
done
echo "Reached MAX_ITERATIONS ($MAX_ITERATIONS) without full completion."
exit 1
```

### 3. Per-iteration agent instructions (`PROMPT.md`)

Inside each single iteration, the agent must follow this exact sequence:

1. Read `prd.json` and `progress.txt` (plus `git status` / recent `git log`) to orient immediately.
2. Select **only the highest-priority story** where `"passes": false`.
3. Implement only that single story—do not scope-creep into subsequent stories.
4. Run all verification commands (typecheck, lint, unit/integration tests).
5. **If checks pass:** Commit changes (`feat: <id> - <title>`), set `"passes": true` in `prd.json`, and append a concise summary (files changed + any codebase gotchas) to `progress.txt`.
6. **If checks fail:** Fix before committing, or document the blocker in `progress.txt` and exit cleanly without flipping `"passes": true`.
7. Emit `<promise>COMPLETE</promise>` **only** if every story in `prd.json` now has `"passes": true`.

### 4. Review the branch before merging

Inspect `git log`, `progress.txt`, and run the full test suite one final time on the feature branch before opening a PR or merging.

## Rules

- **One story per iteration:** Never attempt multiple stories in one context window or flip `"passes": true` when tests/typechecks fail.
- **Always enforce `MAX_ITERATIONS`:** Never run an unbounded `while true` loop without a hard iteration limit and dedicated feature branch.
- **Fresh context every run:** Persist memory in `prd.json`, `progress.txt`, and Git commits—never rely on conversation history surviving across iterations.
- **Do not fabricate completion:** Only output `<promise>COMPLETE</promise>` after verifying every story in `prd.json` is `"passes": true` and checks pass.
- **No unattended runs on `main`:** Always isolate loop commits to a dedicated branch or git worktree.

## Output format

```markdown
# Ralph Loop Run Setup / Summary

- **Branch:** `ralph/<feature-name>`
- **Backlog:** `prd.json` (<completed>/<total> stories passing)
- **Max Iterations Cap:** `<N>`
- **Progress Log:** `progress.txt`
- **Verification Gate:** `<test / typecheck / lint commands>`
```

## Error handling

| Condition | Action |
|-----------|--------|
| Story too large for one context window | Split the story in `prd.json` into smaller independent slices before continuing |
| Same story fails repeatedly across 2+ iterations | Stop loop, inspect `progress.txt` error notes, and resolve blocker manually |
| `MAX_ITERATIONS` reached | Report remaining `"passes": false` stories and exact last test output without merging |

## Examples

**Input:** `Set up a Ralph Loop for 5 user stories in ./payments-service with a max cap of 12 iterations.`

**Output:** Creates `prd.json` with 5 prioritized stories (`passes: false`), initializes `progress.txt` and branch `ralph/payments-updates`, writes `PROMPT.md` and `ralph.sh` enforcing `npm test && npm run typecheck` per iteration with `MAX_ITERATIONS=12`, and stops cleanly once `<promise>COMPLETE</promise>` is emitted.
