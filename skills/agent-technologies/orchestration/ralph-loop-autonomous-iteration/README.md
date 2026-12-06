# ralph-loop-autonomous-iteration

## What it does

Implements the **Ralph Wiggum Loop** (`ralph-loop`) autonomous coding workflow: an external loop spawns a fresh AI agent context per story from a structured `prd.json` backlog, runs tests/typechecks, appends learnings to `progress.txt`, commits cleanly, and repeats until complete or `MAX_ITERATIONS` is reached.

## Why it exists

Asking a single AI session to finish a 10-story backlog causes context bloat, drift, and forgotten test gates. Running one well-defined story per fresh context window keeps reasoning sharp while using Git, `prd.json`, and `progress.txt` as durable memory.

## When to use

- Executing multi-story PRDs or repetitive migrations where each task has automated test/typecheck verification.
- Running bounded autonomous coding loops on a dedicated feature branch.

## When not to use

- Exploratory design work without clear acceptance criteria or automated verification commands.
- Unbounded loops without a `MAX_ITERATIONS` cap or running directly on `main`.

## Requirements

- Git repository on a dedicated feature branch or worktree.
- Automated verification commands (`test`, `typecheck`, `lint`, `build`).
- AI coding CLI (e.g., Claude Code, Codex, Amp) and Bash (`ralph.sh`).

## How to use

1. Split your task list into atomic stories in `prd.json` (`passes: false`).
2. Configure `PROMPT.md` and `ralph.sh` with a safe `MAX_ITERATIONS` ceiling.
3. Run the loop on a feature branch and review `git log` + `progress.txt` before merging.

## Example

```bash
./ralph.sh 10
```

## Limitations

- Requires reliable automated tests; weak tests allow broken code to pass the gate.
- Autonomous loops consume API/subscription tokens per iteration—always enforce `MAX_ITERATIONS`.

## Source and attribution

Originally authored for Community List based on Geoffrey Huntley's Ralph Wiggum Loop pattern and MIT-licensed community implementations (`https://github.com/snarktank/ralph` and `https://github.com/RobinOppenstam/claude-ralph`). No third-party skill files are copied.

## Licence

MIT. See the repository [LICENSE](../../../../LICENSE).
