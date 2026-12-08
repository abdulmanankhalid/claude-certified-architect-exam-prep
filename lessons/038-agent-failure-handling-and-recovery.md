# Agent Failure Handling: Tool Errors, Idempotency, Partial Failure, and Recovery

## What you will learn

- How to report tool failures back to Claude with `is_error` so it can recover instead of crashing the loop.
- How to design error messages that tell the model what to do next (retry, change input, or stop).
- Why side-effecting tools need idempotency keys, and how to handle partial failure with compensating actions.
- How to stop agents that loop on the same failure (retry budgets, stuck detection, escalation).
- Which exam traps appear in agent-failure scenarios.

## Explanation

Lesson 016 covered failures of the *API call* (429s, 5xx, timeouts). This lesson covers failures *inside the agent loop*: a tool errors, returns nothing useful, or half-completes a multi-step task. The model is a good recovery planner **if you give it accurate information**.

### 1. Return tool errors as tool results

If a tool raises, do not crash the loop and do not silently drop the `tool_use` block. Every `tool_use` needs a matching `tool_result` in the next user message (otherwise the next API call is rejected). Mark failures with `is_error`:

```python
try:
    out = run_tool(block.name, block.input)
    result = {"type": "tool_result", "tool_use_id": block.id, "content": out}
except ToolError as e:
    result = {
        "type": "tool_result",
        "tool_use_id": block.id,
        "is_error": True,
        "content": f"{e.code}: {e.message}. {e.hint}",
    }
```

Claude then sees the failure and can fix its arguments, try another tool, or tell the user.

### 2. Write errors for the model, not for a log file

| Weak error | Useful error |
|---|---|
| `Error 500` | `Upstream billing service timed out. Safe to retry once.` |
| `Invalid input` | `date must be ISO format (YYYY-MM-DD); got "next friday".` |
| `Not found` | `No order with id 8841. Use search_orders to find the right id.` |
| `Forbidden` | `User lacks refund permission. Do not retry; escalate to a human.` |

Good errors state: **what failed, whether retrying can help, and what to do instead.** Classify errors:

- **Transient** (timeout, rate limit): retry in your code with backoff *before* involving the model, or tell the model it is safe to retry.
- **Input errors** (bad arguments): return to the model; it can correct them.
- **Permanent / policy** (permission denied, resource gone): tell the model to stop or escalate. Retrying wastes tokens.

Keep errors short and strip stack traces and secrets; the output enters the context window and could expose internals.

### 3. Idempotency for side effects

Retries are safe for reads and dangerous for writes. If `create_refund` times out, did it happen? Blind retry may refund twice.

Fix: have **your code** generate an idempotency key per logical action and pass it to the downstream service:

```python
key = f"{task_id}:{block.id}"          # stable across retries of this tool call
payments.create_refund(order_id, amount, idempotency_key=key)
```

The same key returns the original result instead of creating a duplicate. Do not let the model invent the key; it may generate a new one on each attempt, which defeats the purpose.

### 4. Partial failure and compensation

Multi-step tasks ("book flight, book hotel, charge card") can fail midway. Options:

1. **Checkpoint and resume** (lesson 022): persist completed steps so a restart skips them.
2. **Compensating actions**: undo earlier steps (cancel the flight) when a later one fails. Expose cancel tools and record what was done.
3. **Escalate**: if no safe undo exists, stop and hand to a human (lesson 020) with a summary of the exact state.

Tell the model the true state: "Flight booked (id F1). Hotel booking failed. Card not charged." Never let it assume.

### 5. Preventing failure loops

Agents can retry the same failing call forever. Layer defenses (see also lesson 036):

- **Per-tool retry budget**: after 2 identical failures, return an error saying "Stop retrying this call."
- **Repeated-call detection**: hash `(tool, args)`; if seen N times with errors, intervene.
- **Max iterations** and **token/cost caps** on the loop.
- **Escalation path**: on budget exhaustion, return a structured failure (what was tried, what is blocked) rather than a fabricated success.

Also guard against *silent* failure: a tool that returns an empty list on error looks like "no results", and the model may confidently report a wrong answer. Distinguish "no data" from "could not fetch".

### 6. Final answers must be honest

Instruct the agent (and test in evals, lesson 031) that when a step failed it must report that, not claim completion. Verify critical outcomes in code (e.g. check the refund exists) rather than trusting the model's summary.

## Common exam traps

- **Dropping the `tool_result`** after an exception. Every `tool_use` needs a result, with `is_error: true` for failures.
- **Raising an exception that ends the agent** when the error was recoverable by the model.
- **Retrying non-idempotent writes** without an idempotency key.
- **Letting the model generate idempotency keys** or tenant/identity values.
- **Returning empty success on failure**, causing confident wrong answers.
- **Unbounded retries**; the right answer includes a retry budget and escalation.
- Retrying **permanent** errors (403, validation) as if they were transient.
- Dumping raw stack traces into tool results.

## Practice questions

1. A tool call throws a timeout. Your loop catches the exception and continues without adding anything to `messages`. What happens on the next API call, and what is the fix?
2. `charge_card` sometimes times out after the payment provider already processed the charge. How do you allow safe retries?
3. An agent calls `search_docs` with a bad filter, gets "Invalid input", and repeats the identical call 20 times. List three changes to stop this.

<details>
<summary>Answers</summary>

1. The request fails validation because the previous assistant message contains a `tool_use` with no matching `tool_result`. Fix: always append a `tool_result` for every `tool_use`, using `is_error: true` and a helpful message on failure.
2. Generate a stable idempotency key in your code (e.g. task ID plus tool_use ID) and pass it to the provider so a retry returns the original charge instead of creating a second one. Optionally query the charge status before retrying.
3. (a) Make the error specific and actionable (which field, valid values); (b) add a retry budget or repeated-call detection that tells the model to stop; (c) add a max-iteration cap with escalation or a structured failure response. Cost caps also help.
</details>

## Key takeaways

- Failures go back to the model as `tool_result` with `is_error: true`; never leave a `tool_use` unanswered.
- Error messages should say what failed, whether retry helps, and what to do next.
- Writes need idempotency keys generated by your code; reads can be retried freely.
- Handle partial failure with checkpoints, compensating actions, or human escalation, and report true state.
- Bound retries, detect loops, and never let a failure masquerade as success.
