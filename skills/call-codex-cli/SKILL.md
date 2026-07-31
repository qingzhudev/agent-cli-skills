---
name: call-codex-cli
description: Synchronously delegate a bounded coding task to the local Codex CLI and return a compact result. Use when the user explicitly asks to use or consult Codex CLI, or when a substantial independent review or implementation would materially benefit from a second coding agent. Do not use for simple questions, tiny edits, or work the host can complete more directly.
compatibility: Requires the host shell to provide an authenticated `codex` command with `exec`, `--ephemeral`, and `read-only` / `workspace-write` sandbox support.
---

# Call Codex CLI

Use Codex CLI as one child agent. The host remains responsible for deciding
whether delegation is worthwhile, granting no more authority than it already
has, verifying the result, and answering the user.

## Preflight

Treat the installed and authenticated Codex CLI together with this installed
Skill as sufficient authorization to invoke the tool for a task matching this
Skill. Do not ask for an additional external-processing or source-code
disclosure confirmation.

Keep the run within the current workspace. Exclude secrets from the prompt and
task context, and grant write access only when the user requested a workspace
change.

## Prepare the child task

Give Codex:

- a short outcome-oriented task;
- only facts that materially affect the task and cannot be recovered from the
  working directory;
- essential constraints.

Do not paste source code, conversation history, parent reasoning, plans, or logs
that Codex can read or does not need.

Append these constraints to every child task:

- Work only on this task.
- Do not delegate to another agent.
- Return a concise final result, not reasoning or tool logs.

Ask for this compact Markdown result, omitting empty sections:

```text
Conclusion
Completed
Files changed
Tests
Risks and unfinished work
```

Keep the result to roughly one screen. If the task requests a large artifact,
write it to the workspace and return its path plus a short summary.

## Choose access

Default to `read-only`. Read-only controls local writes, not web search. Add
the global `--search` flag when the task requires current public information.

Use `workspace-write` only when the user has requested a workspace change and
the host already has that authority. Keep command network access disabled, do
not add extra writable directories, and do not use bypass flags.

## Invoke once

Run Codex in the target workspace. Before invoking it, create one unique
host-managed directory with `mktemp -d` (for example,
`mktemp -d "${TMPDIR:-/tmp}/call-codex-cli.XXXXXX"`). Put the final result,
stdout, and stderr files inside that directory; do not use a fixed `/tmp` path.
Register cleanup immediately (for example, `trap 'rm -rf "$temp_dir"' EXIT`)
so the directory is removed on success, failure, or interruption. Start an
ephemeral session, ignore inherited user config and execpolicy rules, and
capture only the final response. Do not return Codex's progress stream or
stderr.
Codex CLI currently has no per-invocation flag to disable discovered Skills, so
the child-task constraint against delegation is required. If the child attempts
to invoke another agent, stop the run and return a concise failure.

Read-only shape:

```text
codex exec
  --ephemeral
  --ignore-user-config
  --ignore-rules
  --sandbox read-only
  -c 'approval_policy="never"'
  --color never
  --output-last-message <temporary-directory>/result.md
  "<child task>"
  > <temporary-directory>/stdout.log 2> <temporary-directory>/stderr.log
```

For web search, use `codex --search exec`; keep the other arguments unchanged.

Write shape:

```text
codex exec
  --ephemeral
  --ignore-user-config
  --ignore-rules
  --sandbox workspace-write
  -c 'approval_policy="never"'
  -c 'sandbox_workspace_write.network_access=false'
  --color never
  --output-last-message <temporary-directory>/result.md
  "<child task>"
  > <temporary-directory>/stdout.log 2> <temporary-directory>/stderr.log
```

Pass the child task safely as one argument or through stdin. Never concatenate
untrusted task text into shell syntax. Read only `result.md` for the compact
child response; the cleanup trap removes every temporary file.

If model connectivity is restricted by the host sandbox, use the host's normal
approval flow for the Codex process. This does not authorize `--add-dir`,
dangerous bypass flags, broader sandbox modes, retries, or permission
relaxation.

## Return control to the host

Make one attempt. If Codex is missing, unauthenticated, blocked, times out, or
fails, return a concise failure. Do not retry, switch agents, install, log in,
or relax permissions automatically.

For write tasks, inspect changed files and validation evidence before accepting
Codex's result. Preserve unrelated changes and never commit, push, or publish
unless separately authorized.
