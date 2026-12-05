# Cost Governance in Production: Budgets, Loop Limits, Usage Attribution, and Runaway Protection

## What you will learn

- Why per-request cost tuning (lesson 011) is not enough, and what "governance" adds
- How to cap agent spend with turn limits, token budgets, and wall-clock timeouts
- How to attribute usage to teams, features, and users with workspaces, API keys, and your own metadata
- How to read the `usage` object to compute real cost, including cache and thinking tokens
- How to detect and stop runaway loops and retry storms before they hit the invoice

## Explanation

Lesson 011 was about making one request cheaper (model choice, batching, caching, output control). **Governance** is about making total spend *predictable and attributable*. A single well-tuned call is cheap; an agent that loops 400 times overnight is not.

### 1. Where cost actually comes from

Cost = input tokens + output tokens (plus cache writes and reads at different rates). Things that surprise teams:

- **Agent loops resend the whole history every turn.** Turn N pays for turns 1..N-1 again (unless cached). Cost grows roughly quadratically with turns.
- **Thinking tokens are output tokens.** A large `budget_tokens` is billed as output even if you never show it.
- **Tool results are input tokens on every later turn.** One 50k-token file dump is paid for again and again.
- **Retries and parallel fan-out multiply cost.** Subagents each carry their own context.

### 2. Hard limits inside the agent

Every agent loop needs more than one exit condition. Combine them:

```python
MAX_TURNS = 25
MAX_TOKENS_TOTAL = 400_000      # input+output across the whole task
DEADLINE_SECONDS = 300

start = time.monotonic()
spent = 0
for turn in range(MAX_TURNS):
    if time.monotonic() - start > DEADLINE_SECONDS:
        return stop("timeout")
    resp = client.messages.create(model=MODEL, max_tokens=2048,
                                  tools=TOOLS, messages=messages)
    spent += resp.usage.input_tokens + resp.usage.output_tokens
    if spent > MAX_TOKENS_TOTAL:
        return stop("token_budget")
    if resp.stop_reason != "tool_use":
        return resp            # normal completion
    messages += run_tools(resp)
return stop("max_turns")
```

Notes:

- `max_tokens` bounds **one response**, not the task. It is not a budget.
- The Agent SDK and Claude Code expose equivalents (for example a max-turns option, and a max-budget option in headless/CI use). Use them in every unattended run.
- When a limit trips, **fail visibly** (return a clear status, log it) rather than silently returning a partial answer as if it were complete.

### 3. Detect loops, not just limits

A turn cap stops disaster but wastes money first. Cheap early detectors:

- **Repeated identical tool calls** (same name and same arguments 3 times in a row) means the agent is stuck. Break out or inject a message telling it to change approach.
- **No progress signal**: the same error message returned by a tool several times.
- **Retry storms**: a failing dependency plus aggressive retries multiplies calls. Use capped exponential backoff with jitter and a circuit breaker (lesson 016).

### 4. Attribution: who spent it?

You cannot govern what you cannot attribute. Layers, from coarse to fine:

| Layer | Mechanism | Good for |
|---|---|---|
| Organization | Console billing and usage reports | Total spend |
| Workspace | Separate workspaces per environment or team, each with its own API keys and (where available) spend or rate limits | Isolating prod from dev, per-team budgets |
| API key | One key per service or pipeline | Finding which service spiked; revoking one without outages elsewhere |
| Request metadata | The `metadata.user_id` field (an opaque ID, not PII such as an email) plus your own logs keyed by feature, tenant, and request ID | Per-user and per-feature cost, abuse detection |

Rule of thumb: separate **keys and workspaces for blast-radius and billing**, and **your own logs for per-feature and per-tenant detail**. Never put secrets or personal data in `metadata`.

### 5. Compute cost from `usage`, not from guesses

Each response reports tokens. Log them on every call:

```python
u = resp.usage
cost = (
    u.input_tokens * IN_RATE
    + u.output_tokens * OUT_RATE
    + (u.cache_creation_input_tokens or 0) * CACHE_WRITE_RATE
    + (u.cache_read_input_tokens or 0) * CACHE_READ_RATE
) / 1_000_000
log.info("llm_call", feature="triage", tenant=t, model=MODEL,
         cost_usd=cost, **u.model_dump())
```

Use the rates from the current pricing page; do not hard-code numbers from memory. Use the **token counting endpoint** to estimate a prompt's size *before* sending it, for example to reject or trim an oversized request in a gateway.

### 6. Budgets and alerts as a system

A practical governance setup:

1. **Per-task cap** in the loop (turns, tokens, time).
2. **Per-tenant or per-user quota** enforced in your gateway before calling the API (for example daily token allowance).
3. **Per-key/workspace limits** as a backstop that cannot be bypassed by a code bug.
4. **Alerts** on anomalies (spend rate versus the trailing average), not only on absolute totals, so a runaway is caught in minutes.
5. **Kill switch**: a config flag that disables a feature or routes it to a cheaper model without a deploy.

### 7. Degrade gracefully instead of failing

When near budget: route to a smaller model, shorten history (compaction, lesson 010), turn off extended thinking, or move non-urgent work to the Batches API (lesson 030). Choose the degradation deliberately; do not let it be "whatever the error handler does".

## Common exam traps

- **"`max_tokens` caps the cost of an agent run."** No. It caps a single response. Use turn, token, and time budgets across the loop.
- **Relying only on the monthly invoice.** It is too late and too coarse. Attribution and alerts must exist before the spike.
- **Putting the user's email in `metadata.user_id`.** Use an opaque ID; the field is for abuse detection, not for PII.
- **Ignoring cache and thinking tokens in cost math.** Cache writes, cache reads, and thinking output all bill at different rates than plain input.
- **One shared API key for everything.** You cannot attribute spend or revoke one service without breaking the rest.
- **Treating a turn limit as sufficient loop protection.** It bounds the damage but you still pay for every wasted turn; add repeated-call detection.
- **Silently returning partial work when a budget trips.** Report the stop reason so callers do not treat it as success.

## Practice questions

1. An overnight agent job cost 40 times the expected amount. The loop only exits when `stop_reason != "tool_use"`, and `max_tokens=1024` is set. What is missing, and what would you add?
2. Your company has a production chatbot and an internal experimentation team using the same organization. Finance wants per-team spend and the ability to cut off experiments without touching production. What structure do you recommend?
3. A teammate computes cost as `(input_tokens + output_tokens) * rate` and finds the bill is consistently different from their estimate on a cache-heavy, thinking-enabled workload. Why?

<details>
<summary>Answers</summary>

1. The loop has no cross-turn budget. `max_tokens` bounds only one response. Add a maximum turn count, a cumulative token budget, and a wall-clock deadline, plus repeated-identical-tool-call detection. Return an explicit stop reason when any limit trips, and alert on spend rate.
2. Use separate workspaces (or at minimum separate API keys) for production and experimentation, with limits on the experimental one. Billing can then be split per workspace, and revoking or limiting the experiment key does not affect production. Add per-feature and per-tenant logging for finer detail.
3. The `usage` object also reports cache creation and cache read tokens, which bill at different rates than plain input, and thinking tokens count as output tokens. The estimate must include each category with its own rate.

</details>

## Key takeaways

- Governance = predictable, attributable, and bounded spend, beyond per-call optimization.
- `max_tokens` is per response. Agents need turn, cumulative-token, and time limits.
- Detect loops early (repeated calls, repeated errors), and fail visibly with a stop reason.
- Attribute with workspaces and keys for billing and blast radius, plus your own per-feature logs; use opaque IDs in `metadata`.
- Compute cost from the `usage` fields, including cache and thinking tokens, using current published rates.
- Layer controls: per-task cap, per-tenant quota, per-key backstop, anomaly alerts, and a kill switch.
