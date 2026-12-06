# coderabbit-cli-code-review

## What it does

Integrates **CodeRabbit CLI** (`coderabbit review --agent`) into local and agent-driven development workflows to review uncommitted changes or feature branches for bugs, race conditions, and security issues before pushing or opening a Pull Request.

## Why it exists

Waiting for PR-time CI bots slows down iteration when bugs and security flaws can be caught locally in seconds. Using `--agent` mode with project context (`CLAUDE.md` / `.coderabbit.yaml`) lets coding agents triage and fix verified findings before commit.

## When to use

- Pre-commit and pre-PR AI code reviews on staged, unstaged, or branch diffs.
- Paired agent workflows (Claude Code, Cursor, Gemini CLI, Codex) fixing CodeRabbit-flagged issues locally.

## When not to use

- Environments without CodeRabbit CLI installed or authenticated when offline-only review is required (use `diff-review-checklist` instead).

## Requirements

- Git repository with local changes or a feature branch.
- CodeRabbit CLI installed (`https://docs.coderabbit.ai/cli`) and authenticated (`coderabbit auth login`).
- An active CodeRabbit plan/account subject to CodeRabbit's service terms.

## How to use

1. Ensure `coderabbit` is installed and authenticated (`coderabbit auth status`).
2. Ask your agent to run `coderabbit-cli-code-review` on your uncommitted changes or branch diff.
3. Review the triaged severity table, let the agent apply confirmed fixes, and verify tests pass.

## Example

```bash
coderabbit review --agent --type uncommitted -c CLAUDE.md
```

## Limitations

- Requires network access and an authenticated CodeRabbit CLI session to run remote CodeRabbit analysis.
- Very large diffs may need to be split or scoped against a narrower base branch.

## Source and attribution

Originally authored for Community List based on official CodeRabbit CLI and Agent Skills documentation (`https://docs.coderabbit.ai/cli` and `https://github.com/coderabbitai/skills`). No third-party proprietary content is copied.

## Licence

MIT. See the repository [LICENSE](../../../../LICENSE).
