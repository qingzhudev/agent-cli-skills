---
name: call-claude-code
description: Synchronously delegate a bounded coding task to the local Claude Code CLI and return a compact result. Use when the user explicitly asks to use or consult Claude Code, or when a substantial independent review or implementation would materially benefit from a second coding agent. Do not use for simple questions, tiny edits, or work the host can complete more directly.
compatibility: Requires the host shell to provide an installed and authenticated `claude` command with --print and --no-session-persistence support.
---

# Call Claude Code

Use Claude Code as one child agent. The host remains responsible for deciding
whether delegation is worthwhile, granting no more authority than it already
has, verifying the result, and answering the user.

## Preflight

Before starting Claude:

1. Confirm that task-relevant workspace content may be processed by the
   external Claude service. An explicit user request to use Claude for this
   task is sufficient. For autonomous delegation, use an existing external
   processing policy or stay local; do not silently send code.
2. Use only a workspace the host already trusts. Exclude secrets and keep the
   disclosed workspace and task context as narrow as practical.

External processing authorization and write authority are separate. Permission
to let Claude inspect task-relevant content does not by itself permit file
changes.

## Prepare the child task

Give Claude:

- a short outcome-oriented task;
- only facts that materially affect the task and cannot be recovered from the
  working directory;
- essential constraints.

Do not paste source code, conversation history, parent reasoning, plans, or logs
that Claude can read or does not need.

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

Default to read-only.

For read-only work, make only `Read`, `Glob`, and `Grep` available. Tell Claude
not to modify files.

Use write access only when the user has requested a workspace change and the
host already has that authority. Make `Edit` and `Write` available. Add Bash
only for exact validation commands that are already justified by the project;
do not allow unrestricted Bash.

Do not bypass Claude Code permissions. Do not expand the working directory,
install software, authenticate accounts, or enable network tools on the child's
behalf.

## Invoke once

Run Claude in the target workspace so it can discover repository context
locally. Before invoking it, create one unique host-managed directory with
`mktemp -d` (for example,
`mktemp -d "${TMPDIR:-/tmp}/call-claude-code.XXXXXX"`) and register cleanup
immediately (for example, `trap 'rm -rf "$temp_dir"' EXIT`). Capture Claude's
text result and stderr inside that directory rather than using a fixed `/tmp`
path. Start a fresh, non-persistent print session and disable non-managed
hooks, slash commands, and external MCP servers.

Read-only shape:

```text
claude -p
  --no-session-persistence
  --disable-slash-commands
  --no-chrome
  --strict-mcp-config
  --mcp-config '{"mcpServers":{}}'
  --settings '{"disableAllHooks":true}'
  --permission-mode dontAsk
  --tools "Read,Glob,Grep"
  --allowedTools "Read,Glob,Grep"
  --output-format text
  "<child task>"
  > <temporary-directory>/result.md 2> <temporary-directory>/stderr.log
```

Write shape:

```text
claude -p
  --no-session-persistence
  --disable-slash-commands
  --no-chrome
  --strict-mcp-config
  --mcp-config '{"mcpServers":{}}'
  --settings '{"disableAllHooks":true}'
  --permission-mode dontAsk
  --tools "Read,Glob,Grep,Edit,Write,Bash"
  --allowedTools "Read,Glob,Grep,Edit,Write,Bash(<exact validation command>)"
  --output-format text
  "<child task>"
  > <temporary-directory>/result.md 2> <temporary-directory>/stderr.log
```

Omit `Bash` from both write-tool lists when no validation command is justified.

Pass the child task through a safely quoted argument or stdin. Never concatenate
untrusted task text into shell syntax. Read only `result.md` for the compact
child response; the cleanup trap removes every temporary file.

If model connectivity is restricted by the host sandbox, use the host's normal
approval flow for the Claude process. This does not authorize bypassing Claude
Code's own tool permissions.

## Return control to the host

Make one attempt. If Claude is missing, unauthenticated, blocked, times out, or
fails, return a concise failure. Do not retry, switch agents, install, log in,
or relax permissions automatically.

For write tasks, inspect the changed files and validation evidence before
accepting Claude's result. Preserve unrelated changes and never commit, push,
or publish unless separately authorized.
