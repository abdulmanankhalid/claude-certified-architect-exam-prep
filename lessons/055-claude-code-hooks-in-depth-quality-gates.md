# Claude Code Hooks in Depth: Lifecycle Events, Decision Output, and Quality Gates

## What you will learn

- The main hook events beyond `PreToolUse` and what each one is best for
- How a hook talks back to the harness: exit codes versus structured JSON output
- How to build quality gates (format, test, block) that Claude cannot skip
- How to avoid infinite loops and security mistakes in hooks
- How to decide between a hook, CLAUDE.md, a permission rule, and a skill

## Explanation

Lesson 006 introduced hooks as "guaranteed behavior". This lesson goes deeper. A hook is a command that the **harness** runs at a lifecycle event. The model never decides whether it runs, so it is the right tool for rules that must hold every time.

### Events and their typical jobs

| Event | Fires | Typical use |
|---|---|---|
| `SessionStart` | A session begins or resumes | Inject context (branch, open tickets, env info) |
| `UserPromptSubmit` | User sends a prompt, before Claude sees it | Add context, block prompts with secrets |
| `PreToolUse` | Before a tool call | Block or modify risky calls (`rm -rf`, edits to `.env`) |
| `PostToolUse` | After a tool call succeeds | Auto-format, lint, log, run quick checks |
| `Stop` | Claude finishes its turn | Quality gate: "tests must pass before you stop" |
| `SubagentStop` | A subagent finishes | Same gate, for delegated work |
| `PreCompact` | Before context compaction | Save notes you do not want lost |
| `Notification` | Claude needs attention | Desktop or chat alert |

Rule of thumb: **Pre** events can *prevent*, **Post** events can only *react* (the action already happened).

### How a hook receives input

The harness sends a JSON object on **stdin** describing the event: session id, working directory, the event name, and for tool events the `tool_name` and `tool_input`. Your script reads it and decides.

```bash
#!/usr/bin/env bash
# .claude/hooks/block-env-edits.sh  (PreToolUse, matcher: Edit|Write)
input=$(cat)
path=$(echo "$input" | jq -r '.tool_input.file_path // empty')
if [[ "$path" == *.env* ]]; then
  echo "Blocked: do not edit env files. Ask the user to change secrets." >&2
  exit 2
fi
exit 0
```

### Talking back: exit codes

| Exit code | Meaning |
|---|---|
| `0` | Success, continue. Stdout is usually shown only to the user (for `UserPromptSubmit` and `SessionStart` it can be added to Claude's context). |
| `2` | **Blocking error.** Stderr is fed back to Claude. For `PreToolUse` the tool call is cancelled; for `Stop` Claude is told to keep going. |
| other | Non-blocking error. Shown to the user, execution continues. |

This is a classic trap: a script that fails with exit `1` does **not** enforce anything. Only the blocking code stops the action.

### Talking back: structured JSON

For finer control, exit `0` and print JSON to stdout. Common fields:

```json
{
  "decision": "block",
  "reason": "Unit tests are failing in tests/test_billing.py. Fix them first."
}
```

`PreToolUse` hooks can also return a permission decision (allow, deny, or ask the user) with a reason, and may adjust the tool input. Use plain exit codes for simple cases and JSON when you need "ask" or messages tailored for Claude.

The `reason` or stderr text is **an instruction to Claude**. Write it so the model can act: say what failed and what to do next.

### Matchers

Tool events accept a `matcher` so the hook runs only for certain tools, for example `Edit|Write` or `Bash`. A narrow matcher saves time and avoids surprises. A hook with no matcher on `PostToolUse` runs after *every* tool call.

```json
{
  "hooks": {
    "PostToolUse": [
      { "matcher": "Edit|Write",
        "hooks": [{ "type": "command", "command": ".claude/hooks/format.sh" }] }
    ],
    "Stop": [
      { "hooks": [{ "type": "command", "command": ".claude/hooks/require-tests.sh" }] }
    ]
  }
}
```

### Pattern: the Stop-hook quality gate

Goal: Claude may not declare "done" while tests fail.

```bash
#!/usr/bin/env bash
# Stop hook
input=$(cat)
# Loop guard: if we already forced a continuation, let Claude stop.
if [[ $(echo "$input" | jq -r '.stop_hook_active') == "true" ]]; then exit 0; fi
if ! npm test --silent >/tmp/test.log 2>&1; then
  tail -20 /tmp/test.log >&2
  exit 2   # Claude sees the failures and keeps working
fi
exit 0
```

Why the loop guard matters: if the tests can never pass (broken environment), the gate would block forever and burn tokens. The input flag `stop_hook_active` says the previous stop was already blocked by a hook. Combine it with a retry cap or a timeout.

### Pattern: PostToolUse formatting

Instead of writing "always run prettier" in CLAUDE.md (advisory), run the formatter in a `PostToolUse` hook on `Edit|Write`. It is deterministic, costs no tokens, and keeps diffs clean.

### Pattern: context injection

A `SessionStart` hook that prints `git status` and the current ticket gives Claude fresh facts at the start of every session. A `UserPromptSubmit` hook can attach the same kind of facts per prompt. Keep the output small; it consumes context.

### Hook safety and design rules

- **Hooks run with your permissions.** They execute shell commands automatically, so treat a hook config like code. In shared repos, review changes to `.claude/settings.json`, and use managed settings (lesson 050) to control which hooks are allowed.
- **Never trust stdin blindly.** `tool_input` can contain attacker-influenced strings (for example, a file name from a prompt-injected document). Quote variables, avoid `eval`, and validate paths.
- **Keep hooks fast.** They run in the loop; a 30-second hook on every edit makes the session crawl. Set timeouts.
- **Make hooks idempotent.** They may run more than once for the same change.
- **Log what they do.** A silent hook that blocks is hard to debug (see lesson 021).
- **Pre hooks are not a sandbox.** Pattern-matching a `Bash` command string is easy to bypass. For hard isolation use sandboxing (lesson 035).

### Choosing the right mechanism

| Need | Use |
|---|---|
| Style tips, architecture context | CLAUDE.md (advisory) |
| "This command is always/never allowed" | Permission rules |
| Must happen on every edit or every stop | Hook |
| Reusable multi-step know-how loaded on demand | Skill (lesson 013) |
| Org-wide enforcement | Managed settings plus hooks (lesson 050) |

In CI (headless mode), hooks still fire, so a `Stop` gate is an easy way to make a CI worker verify its own output.

## Common exam traps

- **"Add it to CLAUDE.md" for a mandatory rule.** CLAUDE.md is guidance. If it must happen every time, use a hook.
- **Exit code 1 to block.** Only exit `2` (or JSON `decision: block`) blocks. Other non-zero codes just report an error.
- **Using `PostToolUse` to prevent an action.** The tool already ran. Use `PreToolUse`.
- **A Stop hook with no loop guard.** An always-failing check traps the agent in an endless, costly loop.
- **Treating a Bash-string matcher as a security boundary.** It is a convenience guard, not isolation.
- **Broad hooks with no matcher.** They slow every tool call and can cause unexpected side effects.

## Practice questions

1. Your team requires that code is auto-formatted after every file edit by Claude. Which mechanism is most reliable, and which event?

2. A `PreToolUse` hook script detects a forbidden command and runs `echo "not allowed"; exit 1`. Claude still runs the command. Why, and how do you fix it?

3. You add a `Stop` hook that runs the full test suite and exits `2` on failure. In a broken CI container the tests always fail, and the job runs up a huge token bill. What went wrong and what do you add?

<details>
<summary>Answers</summary>

1. A **`PostToolUse` hook** with matcher `Edit|Write` that runs the formatter. It is run by the harness, so it is deterministic. A CLAUDE.md instruction is only advisory.

2. Exit code `1` is a non-blocking error, so the harness shows it and continues. Write the message to **stderr and exit `2`** (or return JSON with a deny/block decision and a reason) so the call is cancelled and Claude sees why.

3. The gate blocks Claude from stopping every time, creating an endless fix-and-retry loop. Add a **loop guard** (check `stop_hook_active`), a retry cap, and a hook timeout. Also fix or detect the broken environment first, and use cost limits (lesson 036) as a backstop.

</details>

## Key takeaways

- Hooks are harness-run, so they are deterministic. Use them for rules that must always hold.
- `Pre` events can block; `Post` events can only react.
- Exit `2` blocks and sends stderr to Claude; exit `0` continues; other codes only report.
- A `Stop` hook is a powerful quality gate, but needs a loop guard and a timeout.
- Hook messages are instructions to Claude: make them specific and actionable.
- Hooks run shell code with your permissions: review, validate input, keep them fast, and do not mistake them for a sandbox.
