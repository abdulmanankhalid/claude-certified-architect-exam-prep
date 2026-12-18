# Programmatic Tool Calling: Letting Claude Orchestrate Tools with Code

## What you will learn

- Why classic one-tool-per-turn loops waste tokens and latency on multi-step, data-heavy tasks
- How programmatic tool calling lets Claude write code that calls your tools inside a sandbox
- What stays out of the context window (intermediate results) and what goes in (the final output)
- When code orchestration beats plain tool use, and when it does not
- The security and exam traps: sandbox boundaries, untrusted output, and who executes what

## Explanation

### 1. The problem with the plain loop

In the standard agentic loop (lesson 004), every tool call is a full round trip: the model emits `tool_use`, your code runs it, the **entire result** is appended to the conversation, and the model is sampled again.

Example task: "Which of our 200 customers exceeded their budget this quarter?"

Plain loop:

1. Call `get_customers` -> 200 records enter context.
2. Call `get_spend(customer_id)` 200 times (even in parallel, lesson 026) -> 200 results enter context.
3. Claude compares numbers "in its head".

Costs: huge input tokens (lesson 011), many inference passes, and a real risk of arithmetic or filtering mistakes on large lists.

### 2. The idea: code as the orchestrator

With **programmatic tool calling**, Claude writes a short script in a code execution sandbox. Your tools are exposed to that script as callable functions. Loops, filters, sums, and sorting run as ordinary code.

```python
# Written by Claude, run in the sandbox (illustrative)
over = []
for c in await get_customers():
    spend = await get_spend(c["id"])
    if spend["total"] > c["budget"]:
        over.append({"id": c["id"], "over_by": spend["total"] - c["budget"]})
print(sorted(over, key=lambda r: -r["over_by"])[:10])
```

Only what the script **prints or returns** goes back into Claude's context. The 200 raw records never do.

| Aspect | Plain tool loop | Programmatic tool calling |
|--------|-----------------|---------------------------|
| Inference passes | One per tool round | One for the script, one to read the result |
| Intermediate data | All in context | Stays in the sandbox |
| Filtering, math, loops | Done by the model | Done by deterministic code |
| Best for | Few, dependent, small calls | Many calls, large data, aggregation |

### 3. How it fits the tool protocol

Roughly (check current docs for exact field names):

- You enable the code execution tool and mark which of your tools may be called from code (an opt-in per tool).
- When the script calls one of your tools, the API pauses and returns a tool request to **your** application. Your code still runs the tool and returns the result. The tool implementation, auth, and validation stay under your control.
- The result is fed to the running script, not appended to the chat as a normal message.
- A tool result you return still needs a matching ID, as in lesson 002. The protocol rules do not disappear.

Key point: the sandbox runs Claude's script, but **your servers still execute your tools**. Permissions (lesson 020) and idempotency (lesson 038) still apply to every call the script makes.

### 4. When to use it

Good fit:

- Fan-out over many items (per-customer, per-file, per-row).
- Large intermediate data where only a summary matters.
- Filtering, joining, ranking, or numeric aggregation.
- Conditional logic ("if the first lookup is empty, try the fallback").

Poor fit:

- One or two calls whose results the model must read closely.
- Tools with side effects that need human approval per call. A loop can fire many writes quickly, so gate write tools or keep them out of code-callable sets.
- Tasks where each next step needs model judgment on the previous result.

### 5. Related techniques, and how they differ

- **Tool search** (lesson 047) shrinks the tool **definitions** in context. Programmatic calling shrinks tool **results** and round trips. They combine well.
- **Parallel tool calls** (lesson 026) cut latency, but every result still enters context.
- **Context clearing** (lesson 047) removes old results after the fact. Code orchestration prevents them from entering in the first place.
- **Subagents** (lesson 009) isolate context using separate model instances. Code orchestration uses deterministic code, which is cheaper when no reasoning is needed.

### 6. Safety considerations

- The sandbox is isolated (lesson 035): limit network, filesystem, runtime, and memory.
- Tool results processed by the script may contain injected text (lesson 008). Printing them back raw returns that text to the model. Print structured, minimal summaries.
- Return errors clearly from your tools so the script can handle them. Unhandled exceptions waste a turn.
- Log every tool call made from code for tracing (lesson 021), because there are many calls per model turn.
- Set per-run limits on call count to prevent a runaway loop (lesson 036).

## Common exam traps

1. **"The sandbox executes the tools."** No. The sandbox runs the script. Your application executes your tools and returns results.
2. **"It always saves money."** For one or two small calls, the code step adds overhead. It pays off with many calls or large data.
3. **"Intermediate results are visible to the model."** Only printed or returned output reaches context. That is the point, and also why you must log calls yourself.
4. **"It replaces tool search."** They address different costs: results versus definitions.
5. **"Code removes the need for approval gates."** A script can make dozens of write calls fast. Gates must be enforced in your tool layer.
6. **"Calculations are fine in the model's head."** Deterministic code is more reliable for sums, sorting, and large filters.

## Practice questions

<details>
<summary>Q1. An agent must find the 5 highest-spending accounts out of 3,000. Each account needs a separate API lookup returning about 2 KB. The plain loop is slow and expensive. What change helps most, and why?</summary>

**A1.** Use programmatic tool calling: Claude writes a script that loops over accounts, calls the lookup tool, sorts, and prints only the top 5. The 3,000 raw results stay in the sandbox, so input tokens, inference passes, and arithmetic errors all drop. Parallel calls alone would reduce latency but still put all results into context.
</details>

<details>
<summary>Q2. A team enables code-callable tools including `delete_record`. A script bug loops and deletes many rows. What should they have done?</summary>

**A2.** Keep destructive tools out of the code-callable set, or enforce approval, rate limits, and per-run call caps in the tool layer itself. Because your servers execute the tools, validation and authorization there apply to every call, whether it comes from the model directly or from a script. Idempotency and audit logging also limit the blast radius.
</details>

<details>
<summary>Q3. Which statement is correct? (a) Tool results from code-called tools are appended to the conversation as normal messages. (b) Only the script's printed or returned output re-enters Claude's context. (c) The sandbox calls your tools directly without your application. (d) It makes tool search unnecessary.</summary>

**A3.** (b). Intermediate results stay in the sandbox. Your application still executes the tools (so (c) is wrong), and tool search addresses a different cost, the tool definitions (so (d) is wrong).
</details>

## Key takeaways

- Plain loops put every tool result in context and cost a model pass per round. Code orchestration collapses many calls into one script.
- Claude writes the script, the sandbox runs it, and your application still executes the tools.
- Only the script's final output enters context, so print compact, structured summaries.
- Use it for fan-out, large data, and aggregation. Skip it for few, small, judgment-heavy calls.
- Security still applies: gate write tools, sanitize outputs, cap call counts, and log each call.
- It complements tool search, parallel calls, and context clearing rather than replacing them.
