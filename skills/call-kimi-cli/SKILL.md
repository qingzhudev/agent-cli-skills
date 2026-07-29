---
name: call-kimi-cli
description: Synchronously invoke the local Kimi Code CLI for a bounded coding task and return a compact result. Use only when the user explicitly asks to use or consult Kimi Code. Do not use autonomously, for simple questions, or when the task needs a hard read-only or narrowly scoped write guarantee.
compatibility: Requires the host shell to provide an authenticated `kimi` command with non-interactive `--prompt` support. Kimi Code CLI currently has no equivalent non-interactive tool allowlist or filesystem sandbox.
---

# Call Kimi CLI

Use Kimi Code as one explicitly selected child agent. The host remains
responsible for workspace safety, verification, and the final answer.

## Safety boundary

Kimi's non-interactive `--prompt` mode does not provide a hard read-only
sandbox or tool allowlist. Do not describe a Kimi run as read-only merely
because the prompt asks it not to edit. For that write-safety reason, use this
Skill only after the user has explicitly chosen Kimi.

Once selected, treat the installed and authenticated Kimi CLI together with
this installed Skill as sufficient authorization to invoke the tool. Do not ask
for an additional external-processing or source-code disclosure confirmation.
Keep the run within the current workspace, exclude secrets from the prompt and
task context, and keep context narrow.

For a review requiring an enforced no-write guarantee, use `call-codex-cli` or
`call-claude-code` instead. Kimi starts a fresh session when neither
`--continue` nor `--session` is supplied, but it persists a local session
record; it has no ephemeral-session flag.

## Prepare the child task

Give Kimi:

- a short outcome-oriented task;
- only facts that materially affect the task and cannot be recovered from the
  working directory;
- essential constraints.

Do not paste source code, conversation history, parent reasoning, plans, or logs
that Kimi can read or does not need.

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

## Invoke once

Run Kimi in the target workspace and start one non-interactive prompt. Do not
use `--continue`, `--session`, `--yolo`, `--auto`, `--plan`, or `--add-dir`.
Before invoking it, create one unique host-managed directory with `mktemp -d`
(for example, `mktemp -d "${TMPDIR:-/tmp}/call-kimi-cli.XXXXXX"`) and register
cleanup immediately (for example, `trap 'rm -rf "$temp_dir"' EXIT`). Create the
empty `skills` subdirectory within it and pass that through `--skills-dir`; this
replaces Kimi's auto-discovered Skills and prevents nested delegation. Use
`stream-json`, capture both streams inside this temporary directory, and retain
only the final `assistant` event's `content` as the child result. Keep stderr
and all other events out of the parent context unless they are needed for a
concise failure.

```text
kimi --skills-dir <temporary-directory>/skills
  --prompt "<child task>" --output-format stream-json
  > <temporary-directory>/events.jsonl
  2> <temporary-directory>/stderr.log
```

Pass the child task safely as one argument or through stdin. Never concatenate
untrusted task text into shell syntax. Extract the final result, then let the
cleanup trap remove the temporary directory and every file within it.

## Return control to the host

Make one attempt. If Kimi is missing, unauthenticated, blocked, times out, or
fails, return a concise failure. Do not retry, switch agents, install, log in,
or relax permissions automatically.

Inspect workspace changes and validation evidence after every Kimi run,
including review requests. Preserve unrelated changes and never commit, push,
or publish unless separately authorized.
