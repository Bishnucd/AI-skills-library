# karpathy-guidelines

## What it does

Applies Andrej Karpathy's LLM coding guidelines (**Think Before Coding**, **Simplicity First**, **Surgical Changes**, and **Goal-Driven Execution**) to keep AI coding agents transparent, concise, tightly scoped, and verification-driven.

## Why it exists

AI coding assistants frequently over-engineer simple tasks, invent silent assumptions, refactor unrelated code, and declare success without running checks. Enforcing Karpathy's four behavioral rules cuts diff noise, prevents subtle regressions, and keeps implementations small and verifiable.

## When to use

- Feature implementation, bug fixes, and targeted refactoring with AI coding agents.
- Constraining autonomous or IDE agents (`Claude Code`, `Cursor`, `Codex`, `Antigravity`) to make minimal, surgical edits.

## When not to use

- Intentional repository-wide cleanup/formatting sweeps where broad edits across unrelated files are explicitly requested.

## Requirements

- A software repository workspace with existing test, lint, or build commands.
- Any AI coding agent runtime supporting `SKILL.md` or project instruction files (`CLAUDE.md`).

## How to use

1. Load or reference `karpathy-guidelines` when assigning a coding task to your agent.
2. Review any surfaced assumptions or tradeoffs before the agent starts editing.
3. Verify the resulting surgical diff and the observed test/build output.

## Example

```bash
# Install directly via skills CLI (upstream repository)
npx skills add forrestchang/andrej-karpathy-skills --skill karpathy-guidelines
```

## Limitations

- Behavioral guidelines rely on agent adherence and do not replace automated linters, typecheckers, or test suites.
- Overly literal interpretation of "no refactoring" should not prevent extracting a helper when a single change genuinely duplicates logic inside the new patch.

## Source and attribution

Originally authored for Community List inspired by the MIT-licensed `andrej-karpathy-skills` guidelines (`https://github.com/forrestchang/andrej-karpathy-skills`), derived from Andrej Karpathy's public LLM coding observations. No third-party file text is copied verbatim.

## Licence

MIT. See the repository [LICENSE](../../../../LICENSE).
