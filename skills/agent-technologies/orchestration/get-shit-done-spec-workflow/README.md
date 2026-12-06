# get-shit-done-spec-workflow

## What it does

Implements the Get Shit Done (GSD) context-engineering and spec-driven development workflow (`discuss -> plan -> execute -> verify`), keeping the main agent lightweight and running execution waves in fresh subagent contexts to avoid context rot.

## Why it exists

Long single-session coding conversations accumulate stale file reads, failed attempts, and compacted summaries ("context rot"), causing quality to degrade mid-project. GSD solves this by persisting lightweight `.planning/` specs on disk and dispatching small, falsifiable tasks to fresh subagents.

## When to use

- Multi-phase greenfield builds or non-trivial feature additions in existing repositories.
- Projects requiring structured milestones, parallel non-overlapping execution waves, and atomic commits.

## When not to use

- Trivial one-line edits or quick factual lookups where structured phase planning adds overhead.

## Requirements

- Git repository workspace with runnable build/test commands.
- An agent runtime supporting subagents or fresh session invocation (e.g., Claude Code, Cursor, Codex, Antigravity).
- Optional CLI installation (`npx @opengsd/gsd-core@latest` or `npx get-shit-done-cc@latest`).

## How to use

1. Initialize `.planning/` context (`new-project` or `map-codebase`).
2. Lock key design choices (`discuss`) and decompose the phase into wave plans (`plan-phase`).
3. Run each wave in fresh subagent contexts (`execute-phase`) and verify tests/builds (`verify-phase`).

## Example

```text
Use get-shit-done-spec-workflow to plan and execute Phase 1 (authentication and user settings) in ./my-app.
```

## Limitations

- Requires discipline around test/verification commands; without automated checks, phase verification relies on manual review.
- Note: The original `gsd-build/get-shit-done` repository was archived by contributors and active community maintenance moved to `open-gsd/gsd-core`; always review upstream packages before running `npx` installers.

## Source and attribution

Originally authored for Community List based on the MIT-licensed Get Shit Done (GSD) workflow specification (`https://github.com/gsd-build/get-shit-done` and `https://github.com/open-gsd/gsd-core`). No third-party code is copied.

## Licence

MIT. See the repository [LICENSE](../../../../LICENSE).
