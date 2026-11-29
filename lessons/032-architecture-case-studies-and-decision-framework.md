# Architecture Case Studies: A Decision Framework for Choosing Patterns Under Constraints

## What you will learn

- A repeatable framework for turning requirements into a Claude architecture
- How to map constraints (latency, cost, risk, volume, data sensitivity) to specific design choices
- How to work through three realistic case studies end to end
- How to spot the "over-engineered" and "under-protected" distractors in exam scenarios

## Explanation

Earlier lessons covered the building blocks. Scenario questions on the exam ask you to **combine** them. The skill is not memorizing features; it is reading the constraints and choosing the *simplest* design that satisfies them.

### The five-question framework

Ask these in order for every scenario:

1. **Is the path known in advance?** If yes, use a fixed workflow (chaining, routing, parallelization). Use an agent only when the steps depend on what is discovered (lesson 018).
2. **Who is waiting?** A human in real time means streaming, a smaller model, and caching. Nobody waiting (nightly reports, backfills) means Message Batches for about half the price (lesson 030).
3. **What is the worst action it can take?** Read-only is low risk. Irreversible or external actions (payments, emails, deleting data) need approval gates, least-privilege tools, and hooks enforced outside the model (lessons 008, 020).
4. **Where does the knowledge live?** Fits in the prompt and is reused: prompt caching. Large or changing corpus: RAG with citations. Live systems: tools or MCP servers (lessons 003, 005, 015).
5. **How will you know it works?** Define evals and tracing before launch, not after the first incident (lessons 007, 021, 031).

### A quick mapping table

| Constraint | Typical design response |
|---|---|
| Long, stable system prompt reused on every call | Prompt caching with the stable part first |
| High volume, no deadline | Message Batches |
| Strict JSON for downstream code | Forced tool use or schema-constrained output, plus validation |
| Many tools (dozens) | Narrow the tool set per task, route to specialized subagents |
| Context grows unbounded | Compaction, memory tool, subagents with isolated context |
| Untrusted content in context | Treat as data, least privilege, no secrets reachable |
| Enterprise data residency | Bedrock or Vertex AI deployment (lesson 024) |
| Model upgrades must not break production | Pinned model IDs plus an eval suite (lesson 027) |

### Case study 1: Support-ticket triage

**Requirements:** 50,000 tickets/day, each must be labeled (billing, bug, abuse, other) and given a priority. Results are needed by morning. Output feeds a database.

**Reasoning:**
- Path is fixed (classify, then extract) and nobody is waiting, so a **workflow submitted via Message Batches**. No agent.
- Classification is easy, so use the **smallest capable model**; verify on an eval set before choosing.
- The database needs valid JSON, so use a **forced tool call with a JSON schema** and validate; route failures to a retry or a human queue.
- The shared instructions and few-shot examples go first in the prompt and are **cached**.

```python
# One batch request per ticket (sketch)
{
  "custom_id": f"ticket-{t.id}",
  "params": {
    "model": PINNED_SMALL_MODEL,
    "max_tokens": 200,
    "system": [{"type": "text", "text": TRIAGE_RULES,
                "cache_control": {"type": "ephemeral"}}],
    "tools": [TRIAGE_TOOL],
    "tool_choice": {"type": "tool", "name": "record_triage"},
    "messages": [{"role": "user", "content": t.body}],
  },
}
```

Note the ticket body is untrusted. It is only ever *data* to classify, and the model has no tools that can act on it.

### Case study 2: Customer-facing refund assistant

**Requirements:** Chat, answers in seconds, can look up orders and issue refunds up to a limit.

**Reasoning:**
- Steps depend on the conversation, so a **tool-using agent loop** with streaming for perceived latency.
- Tools: `get_order` (read-only) and `issue_refund`. Keep them few and clearly described.
- Refund is a **consequential action**. Enforce the limit **in the tool's code or a PreToolUse-style hook**, not only in the prompt. Above the limit, require **human approval**.
- Authenticate the customer in your backend, and pass the customer ID into the tool from the session, **never from model-generated text**.
- Log full traces and run agent evals that check outcomes (was the right refund issued?) and trajectories (did it avoid unneeded calls?).

### Case study 3: Codebase-wide migration with Claude Code

**Requirements:** Update an API usage across 400 files, with tests, reviewed before merge.

**Reasoning:**
- Explore in **plan mode** first, then execute (lesson 028).
- Put conventions and the test command in **CLAUDE.md**.
- Split the work: **parallel sessions or subagents** per directory so each has clean context.
- A **hook** runs the formatter and tests after edits. Run **headless in CI** for repeatable batches, and require a human PR review.

### Spotting distractors

Exam options often fail in one of two ways:

- **Over-engineered:** a multi-agent system for a fixed three-step task; extended thinking on a trivial classifier; fine-tuning-style thinking when a prompt change would do.
- **Under-protected:** a prompt that says "never refund over $100" as the only control; giving an agent that reads web pages the credentials for production systems; no evals before swapping models.

The best answer is usually the **simplest design that still has a hard control at each real risk**.

## Common exam traps

- **"Use an agent because it is more powerful."** More autonomy means more cost, latency, and risk. Prefer a workflow when steps are known.
- **Relying on the prompt for a security or business rule.** Prompts are guidance; code, permissions, and hooks are enforcement.
- **Using real-time calls for a deadline-free bulk job.** Batches are cheaper.
- **Ignoring the stated constraint.** If the scenario says "data must stay in our cloud account," the answer involves Bedrock or Vertex AI, whatever else looks good.
- **Picking the largest model by default.** Choose by evals, and consider routing easy cases to a smaller model.
- **Putting model-supplied identifiers in authorization decisions.** Take identity from the authenticated session.

## Practice questions

1. A company must summarize 2 million archived documents. Results are needed within a week and cost matters most. What design fits?
2. A support agent can send emails to customers. Security asks how to ensure it never emails addresses outside the customer's account. What is the strongest control?
3. A scenario describes a fixed pipeline: extract fields from an invoice, validate them against a vendor list, then write a record. A candidate proposes an autonomous multi-agent system. What is the best response?

<details>
<summary>Answers</summary>

1. Use **Message Batches** with a small, eval-validated model, a cached shared prompt, and structured output. There is no latency requirement, so batching gives the largest savings. Add retries for failed items.
2. Enforce it **in the tool implementation** (or a hook): the email tool only accepts a recipient derived from the authenticated account and rejects anything else. Prompt instructions alone are not a guarantee, especially with untrusted content in context.
3. Recommend a **prompt-chaining workflow** with code-level validation. The path is known in advance, so an agent adds cost, latency, and unpredictability without benefit.

</details>

## Key takeaways

- Start from constraints: path known? who is waiting? worst action? where is the knowledge? how will you measure it?
- Prefer the simplest design that meets the requirements; add autonomy only when the path is unpredictable.
- Enforce rules with code, permissions, and hooks. Use prompts for guidance.
- Match cost levers to the workload: caching for repeated context, batches for offline volume, smaller models for easy tasks.
- Always pair a design with evals and tracing, and pin model versions.
