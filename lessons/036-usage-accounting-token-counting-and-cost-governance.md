# Usage Accounting: Token Counting, Cost Attribution, and Budget Guardrails

This lesson builds on [Lesson 011](011-cost-and-latency-tradeoffs.md) (how to make calls cheaper), [Lesson 021](021-observability-and-tracing-for-agents.md) (tracing), and [Lesson 034](034-advanced-prompt-caching-strategies.md) (caching). Those lessons show how to reduce cost. This one shows how to **measure, attribute, and cap** it.

## What you will learn

- How to read the `usage` object on every response, including cache fields
- How to estimate cost before sending a request (token counting)
- How to attribute spend to features, tenants, and agent runs
- How to enforce budgets in agent loops (turn, token, and dollar caps)
- How to spot cost anomalies and which levers to pull first

## Explanation

### The `usage` object is the source of truth

Every Messages API response reports what was billed:

```json
"usage": {
  "input_tokens": 120,
  "cache_creation_input_tokens": 4000,
  "cache_read_input_tokens": 0,
  "output_tokens": 350
}
```

Key points:

- `input_tokens` counts only the **uncached** input after the last cache breakpoint. Total prompt size is the sum of `input_tokens`, `cache_creation_input_tokens`, and `cache_read_input_tokens`. A dashboard that only plots `input_tokens` will look cheap while hiding a large cached prompt.
- Cache writes and cache reads are priced differently from base input (writes cost more, reads cost much less). Cost = each bucket x its own rate.
- `output_tokens` includes thinking tokens when extended thinking is on (see [Lesson 014](014-extended-thinking.md)). Output is usually the most expensive bucket per token.
- When streaming, final usage arrives near the end of the stream (the `message_delta` event). Record it there, not from the first event.
- Tool definitions, system prompt, and tool results all count as input on every turn.

Never compute billing from your own character counts. Log what the API returns.

### Token counting before you send

The API offers a **token counting** endpoint that takes the same shape as a Messages request (model, system, tools, messages) and returns the input token count without running the model.

```python
count = client.messages.count_tokens(
    model=MODEL,
    system=system_prompt,
    tools=tools,
    messages=messages,
)
print(count.input_tokens)
```

Use it to:

- Decide whether a request fits the context window before you hit an error
- Choose between trimming, summarizing, or compacting history (Lesson 010)
- Estimate cost of a batch job before submitting it (Lesson 030)
- Check that a prompt change did not silently inflate the prefix

Limits to remember: it counts **input only** (output is unknown until generated), the result is an estimate that can differ slightly from billed tokens, and counts differ **between models** because tokenizers differ. Re-count after switching models (Lesson 027).

### Attribute cost: who spent what

A total monthly bill is not actionable. Attach metadata to every call you log:

| Dimension | Why |
|---|---|
| Feature / endpoint | Find which product surface is expensive |
| Tenant or user ID | Per-customer margins, abuse detection |
| Model and version | Compare tiers, catch accidental upgrades |
| Agent run ID + turn number | See cost per task and per step |
| Prompt version | Link regressions to prompt changes |

Two common approaches: write a structured log row per call (tokens by bucket, model, tags, computed cost), and/or use separate workspaces or API keys per environment or team so the provider's console can split usage for you. Keep **tags out of the prompt** itself: changing the prompt to carry a user ID would break caching. Never put personal data in tags or logs you do not need.

The metric that matters is usually **cost per successful task**, not cost per call. An agent that is cheap per call but needs 40 turns, or fails and retries, can be more expensive than a pricier model that finishes in 5. Pair cost metrics with eval success rates (Lessons 007 and 031).

### Budgets and guardrails in agent loops

An agent loop (Lesson 004) can run away: a tool keeps failing, the model keeps retrying, and context grows every turn. Because each turn resends the whole history, cost grows roughly **quadratically** with turn count unless caching absorbs it.

Enforce limits in code, outside the model:

```python
MAX_TURNS, MAX_OUTPUT_TOKENS_TOTAL, MAX_USD = 25, 200_000, 2.00
spent_usd = out_total = 0

for turn in range(MAX_TURNS):
    resp = client.messages.create(..., max_tokens=2048)
    spent_usd += price(resp.usage)
    out_total += resp.usage.output_tokens
    if spent_usd > MAX_USD or out_total > MAX_OUTPUT_TOKENS_TOTAL:
        return stop_with_partial_result("budget exceeded")
    if resp.stop_reason != "tool_use":
        break
```

Layers of control:

1. **Per request**: `max_tokens`, thinking budget, short tool outputs.
2. **Per run**: max turns, max cost, wall-clock timeout. The Agent SDK exposes turn and budget limits for this purpose (Lesson 023).
3. **Per tenant**: quotas and rate limits so one customer cannot drain the budget; handle 429s with backoff (Lesson 016).
4. **Per organization**: spend limits and alerts configured with your provider.

When a cap trips, return a useful partial result or ask a human (Lesson 020) rather than failing silently.

### Reading anomalies: which lever first?

| Symptom | Likely cause | First lever |
|---|---|---|
| Input cost jumped, same traffic | Prefix changed, cache hit rate fell | Check `cache_read_input_tokens` ratio; fix prompt ordering (Lesson 034) |
| Output cost jumped | Verbose answers, thinking budget raised | `max_tokens`, concise instructions, lower thinking budget |
| Cost per task up, per call flat | More turns or retries | Inspect traces for loops; fix tool errors |
| One tenant dominates | Abuse or heavy legitimate use | Per-tenant quotas |
| Non-urgent work is expensive | Using synchronous calls | Move to Batches (Lesson 030) |
| Simple tasks on top-tier model | No routing | Route to a smaller model (Lesson 018) |

Useful dashboard metrics: cache hit rate = `cache_read / (cache_read + cache_creation + input)`, tokens per task, turns per task, p95 cost per task, and error/retry rate.

## Common exam traps

- **Treating `input_tokens` as total prompt size.** With caching it excludes cache reads and writes.
- **Assuming token counts are portable across models.** Tokenizers differ; recount.
- **Expecting the count endpoint to predict output cost.** It only counts input.
- **Relying on the model to "stay within budget".** Budgets must be enforced in code.
- **Putting user or tenant IDs in the prompt for tracking.** It breaks cache prefixes and leaks data; use logging metadata.
- **Optimizing cost per call instead of cost per successful task.**
- **Forgetting thinking tokens** are billed as output tokens.
- **Reading usage from the start of a stream** instead of the final event.

## Practice questions

1. A dashboard shows `input_tokens` fell 90% after enabling prompt caching, but the invoice barely moved. What is the most likely explanation?
2. Your agent's cost per call is stable, yet cost per completed task doubled this week. Which two things do you check first?
3. You are migrating from one model to another and want to confirm your 180k-token prompt still fits comfortably. What do you do?

<details>
<summary>Answers</summary>

1. `input_tokens` only counts uncached tokens. The prompt moved into `cache_creation_input_tokens` and `cache_read_input_tokens`, which are still billed (writes at a premium, reads at a discount). Compute cost from all buckets with their own rates, and check the cache hit rate; a low hit rate means you are paying write prices repeatedly.
2. Turns per task and retry/failure rate, via traces. More turns means resending a growing history, so cost per task rises even if each call looks the same. Look for failing tools, loops, or a prompt change that causes extra steps.
3. Call the token counting endpoint with the **new model**, the real system prompt, tools, and messages, since tokenizers differ across models. Do not reuse counts from the old model. Leave headroom for output tokens and any thinking budget.

</details>

## Key takeaways

- Bill from the API's `usage` object; sum all four buckets, each at its own rate.
- Token counting estimates **input** before sending; recount per model.
- Attribute cost with logging metadata (feature, tenant, model, run, prompt version), not prompt text.
- Track **cost per successful task**, cache hit rate, and turns per task.
- Enforce turn, token, and dollar caps in code at request, run, tenant, and org levels.
- Diagnose anomalies by bucket first: cache fields, output, then turn count.
