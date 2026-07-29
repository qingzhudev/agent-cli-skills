# agent-cli-skills

Portable Skills that let an AI agent call CLI-based coding agents.

## Available

- [`call-claude-code`](skills/call-claude-code/SKILL.md) — synchronously
  delegate one bounded coding task to Claude Code.
- [`call-codex-cli`](skills/call-codex-cli/SKILL.md) — synchronously delegate
  one bounded coding task to Codex CLI with an enforced sandbox.
- [`call-kimi-cli`](skills/call-kimi-cli/SKILL.md) — synchronously invoke Kimi
  Code when the user explicitly authorizes it.

## Calling model

A Skill starts one fresh child-agent session synchronously. The host waits for
the compact result, verifies important claims, and continues the user task.
Give the child a short task plus only context it cannot recover from the
workspace. Calls default to read-only and never exceed the host's authority.

Kimi Code's non-interactive CLI does not currently offer a hard read-only
sandbox or tool allowlist. Its Skill is explicit-user-only and must not be used
when a hard no-write guarantee is required.

The host owns scheduling: sequential by default, parallel only for independent
read-only tasks, and at most one writer per workspace.

## License

MIT
