# Securing Agent Execution: Sandboxing, Credential Isolation, and Blast-Radius Control

This lesson builds on [Lesson 008](008-guardrails-and-prompt-injection.md) (prompt injection) and [Lesson 020](020-human-in-the-loop-and-approval-gates.md) (approval gates). Those lessons reduce the chance of a bad action. This one limits the damage when one happens anyway.

## What you will learn

- Why you must design as if the model **will** be tricked eventually
- How sandboxing (filesystem, network, process) limits blast radius
- How to keep secrets out of the model's context and reach
- How to apply least privilege to tools, MCP servers, and CI jobs
- How to combine preventive, detective, and recovery controls

## Explanation

### Assume compromise: defense in depth

Prompt-injection defenses are probabilistic. A model that reads a web page, an issue comment, or a PDF can be steered by text in it. So the architecture must stay safe **even if the model follows malicious instructions**. Ask: "If the model is fully hijacked, what is the worst it can do with the access I gave it?" That worst case is the **blast radius**. Shrink it with controls that do not depend on the model behaving.

The risky combination (sometimes called the "lethal trifecta") is an agent that has all three of:

1. Access to **private data**
2. Exposure to **untrusted content**
3. A way to **send data out** (network, email, URL fetch, commit)

Remove at least one leg. Often the easiest is the third: block outbound network.

### Sandboxing

Run code-executing tools (bash, file edits, code interpreters) inside an isolated environment, not on the host.

| Layer | Control | Example |
|---|---|---|
| Filesystem | Mount only the project directory; read-only where possible | Container with a bind mount of `./repo` |
| Network | Deny by default, allow-list required hosts | Egress proxy allowing only the package registry |
| Process | Non-root user, no privileged mode, CPU/memory/time limits | `--user 1000 --memory 2g --pids-limit 256` |
| Lifetime | Ephemeral; destroy after the task | Fresh container or VM per job |

Key point: a **permission prompt** is a policy the harness enforces on the model; a **sandbox** is enforced by the operating system. Prefer OS-level enforcement for anything that matters, because it holds even if a rule is misconfigured or bypassed. Claude Code and the Agent SDK offer both: permission rules (allow/deny/ask) and sandboxed execution of shell commands. Use them together.

### Keep secrets out of the model's reach

- **Never put secrets in prompts, CLAUDE.md, or tool results.** Anything in context can be echoed, logged, or exfiltrated.
- **Tools hold credentials, the model does not.** The model calls `create_ticket(title)`. Your tool code reads the API key from a secret manager. The key never appears in a message.
- **Use short-lived, scoped tokens** (for example, valid for 15 minutes with read-only access to one repo) rather than long-lived admin keys.
- **Redact tool output.** If a tool might return `.env` contents or auth headers, filter them before they enter the conversation.
- **Deny reads of sensitive paths** (`.env`, `~/.ssh`, cloud credential files) in permission rules and keep them out of the sandbox mount.

```python
# Good: the credential lives in the tool, not the prompt.
def create_ticket(title: str) -> dict:
    token = secrets.get("TICKET_API_TOKEN")   # fetched server-side
    resp = http.post(URL, json={"title": title[:200]},
                     headers={"Authorization": f"Bearer {token}"})
    return {"id": resp.json()["id"]}          # no headers, no token echoed
```

### Least privilege for tools and servers

- **Narrow tools beat general ones.** `read_invoice(id)` is safer than `run_sql(query)`. If you must offer SQL, connect with a read-only database role limited to needed tables.
- **Separate read and write tools**, and gate write tools with approval ([Lesson 020](020-human-in-the-loop-and-approval-gates.md)).
- **Validate arguments in code**, not in the prompt: allow-list paths, cap sizes, check IDs belong to the current user. The model's input is untrusted input.
- **Scope MCP servers** per task. Enable only the servers a workflow needs. Third-party MCP servers run with your privileges and can return injected text, so review and pin them ([Lesson 029](029-mcp-advanced-auth-sampling-and-production.md)).
- **Give subagents less than the parent.** A subagent that reads untrusted web content should have no write or shell tools ([Lesson 009](009-multi-agent-and-subagents.md)).
- **Enforce authorization on the user's behalf.** The agent should act with the end user's permissions, not a shared super-user, so it cannot reach data the user could not.

### Claude Code in CI

When Claude Code runs headless in CI ([ci-notes](../ci-notes.md)), nobody is there to approve prompts, so the controls must be baked in:

- Grant the job token only the permissions needed (for example, `contents: read`, `pull-requests: write`).
- Allow-list specific tools and commands. Do not use a "skip all permission checks" mode outside a throwaway sandbox with no secrets and restricted network.
- Do not expose deployment secrets to jobs that process untrusted input such as fork PRs or issue text.
- Treat model output as untrusted before it reaches a shell, a merge, or a deploy. Require a human or a deterministic check for those steps.

### Three kinds of control

| Kind | Purpose | Examples |
|---|---|---|
| Preventive | Stop the action | Sandbox, deny rules, scoped tokens, egress allow-list |
| Detective | Notice it | Tool-call logs and traces ([Lesson 021](021-observability-and-tracing-for-agents.md)), alerts on unusual destinations |
| Recovery | Undo it | Git branches and checkpoints, backups, token revocation, kill switch |

Good designs have all three. Logging alone does not protect you; a sandbox alone does not tell you that you were attacked.

## Common exam traps

- **"Tell the model in the system prompt never to reveal the key."** Instructions are not a security boundary. Keep the key out of context.
- **"Approval prompts make the sandbox unnecessary."** Approval fatigue is real, and prompts can be misconfigured. OS-level isolation is the backstop.
- **Skipping permission checks "because CI is isolated."** Only valid if the environment truly is a disposable sandbox with no secrets and limited network.
- **Using one broad admin token for convenience.** It maximizes blast radius. Use scoped, short-lived credentials.
- **Trusting subagent or MCP output as safe** because it came from "our" system. It may relay untrusted content.
- **Fixing exfiltration by filtering the model's output only.** Block the channel (egress controls) too.

## Practice questions

<details>
<summary>Question 1: An agent summarizes customer emails (untrusted), can query the customer database, and can fetch arbitrary URLs. Which single change most reduces exfiltration risk?</summary>

**Answer:** Remove the ability to send data out: restrict URL fetching to an allow-list (or remove it). The agent has private data, untrusted content, and an outbound channel; breaking one leg of that combination is the most effective fix. Prompt wording alone is not a boundary.
</details>

<details>
<summary>Question 2: A team stores an API key in CLAUDE.md so the agent can call an internal service. What should they do instead?</summary>

**Answer:** Move the key into the tool or MCP server implementation, fetched from a secret manager and scoped and short-lived if possible. The model should call a tool and never see the credential. Anything in CLAUDE.md or context can be echoed, logged, or exfiltrated.
</details>

<details>
<summary>Question 3: Why run shell commands in a container even when Claude Code already has permission rules?</summary>

**Answer:** Permission rules are enforced by the harness and can be misconfigured, too broad, or worn down by approval fatigue. A container enforces limits at the OS level (filesystem, network, process, lifetime), so it still bounds the damage if the model is hijacked or a rule is wrong. Use both as layers.
</details>

## Key takeaways

- Design for a hijacked model: limit what it can reach, not just what it is told.
- Break the trifecta: private data + untrusted content + outbound channel.
- Sandboxes (OS-enforced) are stronger than prompts or permission rules alone; use them together.
- Credentials belong in tool code, scoped and short-lived, never in context.
- Apply least privilege to tools, MCP servers, subagents, and CI tokens; validate arguments in code.
- Combine preventive, detective, and recovery controls.
