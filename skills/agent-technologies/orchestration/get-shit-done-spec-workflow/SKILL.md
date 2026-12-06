---
name: get-shit-done-spec-workflow
description: Implements the Get Shit Done (GSD) context-engineering and spec-driven development workflow using lightweight orchestrators, fresh subagent execution waves, and phase verification to prevent context rot. Use when running /gsd commands or executing multi-phase greenfield or brownfield coding projects.
license: MIT
metadata:
  author: community-list
  version: "1.0.0"
  created: "2026-12-06"
---

# Get Shit Done (GSD) Spec Workflow

Prevents **context rot** on multi-step engineering projects by keeping the main orchestrator context lightweight and dispatching fresh subagent contexts through a strict `discuss -> plan -> execute -> verify` phase lifecycle backed by persistent `.planning/` artifacts.

## When to use

- Building multi-phase features or greenfield projects where a single long conversation degrades code quality.
- Onboarding onto a brownfield codebase (`map-codebase` / `onboard`) before planning changes.
- Running or replicating the GSD lifecycle (`/gsd:new-project`, `/gsd:discuss`, `/gsd:plan-phase`, `/gsd:execute-phase`, `/gsd:verify-phase`) in Claude Code, Cursor, Codex, or Antigravity.

Do not use this skill for one-file typo fixes or quick Q&A where multi-phase planning adds unnecessary overhead.

## Inputs

| Input | Required | Notes |
|-------|----------|-------|
| Project workspace | yes | Target repository root (greenfield or existing codebase) |
| Goal / milestone scope | yes | Problem statement, feature specs, or existing roadmap |
| Runtime mode | no | Installed GSD runtime (`npx @opengsd/gsd-core@latest` or `npx get-shit-done-cc@latest`) or manual subagent orchestration |

## Workflow

### 1. Initialize or map the codebase

- **Greenfield:** Run `/gsd:new-project` (or create `.planning/PROJECT.md`, `REQUIREMENTS.md`, and `ROADMAP.md`) by interviewing the user about scope, constraints, tech stack, and acceptance criteria.
- **Brownfield:** Run `/gsd:onboard` or `/gsd:map-codebase` to inspect directory structure, build/test commands, architecture patterns, and conventions into concise `.planning/` summaries so downstream subagents do not waste context rediscovering the repo.

### 2. Discuss implementation decisions (`/gsd:discuss`)

Before generating task plans for a phase, surface gray areas (API shapes, data schemas, UI states, auth boundaries, edge cases) and lock decisions into a phase context file so subagents never guess.

### 3. Plan falsifiable waves (`/gsd:plan-phase`)

1. Break the phase into small, independent XML/Markdown task plans (`2–3` focused tasks per plan) with explicit:
   - Target files to read/modify
   - Concrete implementation steps
   - Automated verification command (`test`, `typecheck`, `lint`, `build`)
2. Group non-overlapping plans into parallel **execution waves** and sequential dependent waves so parallel workers never edit the same files simultaneously.

### 4. Execute in fresh subagent contexts (`/gsd:execute-phase`)

1. Keep the orchestrator lightweight: pass only the phase context, plan file, and exact file paths to each subagent.
2. Execute each wave in a clean subagent context window so earlier failed attempts and noisy file reads do not pollute reasoning.
3. Require each worker to run its verification command and create an atomic git commit (or clean patch summary) per completed plan before reporting back.

### 5. Verify deliverables and advance (`/gsd:verify-phase`)

1. Run full project checks (test suite, build, lint) and verify every requirement in the phase spec against actual outputs—never trust self-reported success without command evidence.
2. Fix any regressions in a targeted follow-up task, update `.planning/STATE.md`, and advance to the next phase.

## Rules

- Keep the orchestrator thin: do not load huge codebases or long diffs into the coordinator's context window when a fresh subagent can read and execute a bounded plan.
- Never proceed to `execute-phase` without explicit verification commands defined for every task.
- Never parallelize plans that modify overlapping files in the same wave.
- Prefer active, audited community forks (`open-gsd/gsd-core`) and verify package contents before running external `npx` installers.

## Output format

```markdown
# GSD Phase Summary: <Phase Name>

- **Planning Artifacts:** `.planning/PROJECT.md`, `.planning/ROADMAP.md`, `.planning/STATE.md`
- **Waves Executed:**
  - Wave 1: `<plan-1>` (files, commit/status, verification command result)
- **Verification:** `<full test/build command & pass/fail output>`
- **Next Phase:** `<next milestone or "Complete">`
```

## Error handling

| Condition | Action |
|-----------|--------|
| Ambiguous requirements during `plan-phase` | Pause and resolve via `discuss` before spawning execution subagents |
| Subagent hits a test failure or file conflict | Halt wave progression, diagnose in a fresh debug task, and re-verify |
| Context tracking drifts from codebase after manual edits | Re-run `/gsd:map-codebase` before planning the next phase |

## Examples

**Input:** `Use get-shit-done-spec-workflow to build an invoice export feature in ./billing-app.`

**Output:** Maps the codebase into `.planning/`, locks export format and auth decisions via `discuss`, splits backend CSV/PDF endpoint and frontend download UI into Wave 1/Wave 2 plans with `vitest` verification commands, executes each plan in a fresh subagent context, and verifies the full test suite passes before completing the phase.
