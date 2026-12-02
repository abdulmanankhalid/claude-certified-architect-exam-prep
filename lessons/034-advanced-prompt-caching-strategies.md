# Advanced Prompt Caching: Breakpoint Placement, Invalidation, Break-Even, and Agent Strategies

This lesson builds on [Lesson 003](003-prompt-caching.md). You already know what `cache_control` does; here you learn how to design for high hit rates and how to reason about the cost.

## What you will learn

- How to place breakpoints for multi-turn chats and agent loops
- What invalidates a cache, including less obvious causes (tool changes, thinking settings, model switches)
- How to compute the break-even point of caching, including the longer-lifetime option
- How to diagnose a low hit rate from `usage` fields
- How caching interacts with context management and multi-agent designs

## Explanation

### Recap in one line

Caching reuses the processed **input prefix** (tools, then system, then messages). A hit needs a byte-identical prefix up to a breakpoint. Output is never cached.

### Breakpoint placement for conversations

In a multi-turn chat, each request is the previous request plus new turns. Put a breakpoint on the **last block of the latest message**. On the next turn, the earlier prefix is read from cache and only the new turns are processed.

```python
def with_cache_marker(messages):
    # Mark only the final content block of the final message.
    last = messages[-1]
    if isinstance(last["content"], str):
        last["content"] = [{"type": "text", "text": last["content"]}]
    last["content"][-1]["cache_control"] = {"type": "ephemeral"}
    return messages
```

The API looks back from a breakpoint over a limited number of earlier blocks for a matching entry. If a single turn adds a very large number of blocks (for example, many tool results), the earlier entry may fall outside that lookback window. Adding an extra, earlier breakpoint keeps a reachable match. Check current docs for the exact window.

Use breakpoints for different **change rates**:

| Breakpoint | Content | Changes |
|---|---|---|
| 1 | Tool definitions + core system prompt | Rarely (deploys) |
| 2 | Retrieved reference docs for this session | Per session |
| 3 | End of conversation so far | Every turn |

Only a small fixed number of breakpoints is allowed per request, so spend them on boundaries where the content below changes more often than the content above.

### Agent loops

In the agentic loop ([Lesson 004](004-agentic-loop.md)) every iteration resends the whole history, so caching matters most here. Each iteration appends an assistant turn and a tool result; moving the final breakpoint forward each iteration means iteration N reads everything from iteration N-1. Without caching, cost grows roughly with the **square** of the number of steps (you re-pay for the whole history each step); with caching, the repeated part is billed at the cheaper read rate.

### What invalidates the cache

Caching is hierarchical: tools, then system, then messages. A change invalidates that level **and everything after it**.

- Changing, adding, removing, or **reordering tool definitions** invalidates tools, system, and messages.
- Editing the system prompt keeps the tools cache but invalidates system and messages.
- Editing an earlier message invalidates from that message onward.
- **Switching models** gives a separate cache (caches are per model).
- Toggling features that change the prompt the model sees, such as turning extended thinking on or changing its settings, can invalidate cached message prefixes. Verify against current docs ([Lesson 014](014-extended-thinking.md)).
- Different workspace or organization means a different cache; caches are not shared across them.
- Non-deterministic serialization (for example, dict key order that changes, or timestamps inside tool descriptions) silently breaks hits.

A related trap with context management ([Lesson 010](010-context-window-management.md)): **trimming or summarizing old turns rewrites the prefix**, so you pay a cache write again. Compact in occasional large steps rather than editing history every turn.

Dynamic tool lists are another common offender. If you add and remove tools per request (see tool overload in [Lesson 019](019-tool-design-for-agents.md)), you reset the cache each time. Prefer a stable tool set, and constrain use with instructions or `tool_choice` where possible, since `tool_choice` changes can affect cached message content.

### Cost reasoning: break-even

Prices are expressed as multipliers on the base input price (check current pricing for exact values; the shape below is what matters):

- Cache **write**, default lifetime: a premium over base (about 1.25x).
- Cache **write**, longer lifetime option: a larger premium (about 2x).
- Cache **read**: a steep discount (about 0.1x).

Worked example with default numbers. Prefix of P tokens, reused R times after the first write:

- Without caching: `(1 + R) * P * 1.0`
- With caching: `P * 1.25 + R * P * 0.1`

For R = 1: 2.0P vs 1.35P, already cheaper. So **one** reuse within the lifetime is enough to profit. The risk is not the premium; it is the entry **expiring before reuse**, which means you pay 1.25x and never get a read.

Choosing a lifetime:

- Traffic more often than every few minutes: default lifetime. Each hit refreshes it.
- Gaps longer than the default but within the longer option (for example, a support tool used every 10-30 minutes, or an agent that pauses for human approval, [Lesson 020](020-human-in-the-loop-and-approval-gates.md)): consider the longer lifetime, since the higher write price is repaid by avoiding repeated writes.
- Offline bulk work: see [Lesson 030](030-batch-processing-and-files-api.md). Batches can use caching too, but hits are best effort because requests run in any order, so the longer lifetime helps.

Latency also improves on hits because the prefix is not reprocessed, which is most visible for long prompts.

### Diagnosing a low hit rate

Log these `usage` fields for every request ([Lesson 021](021-observability-and-tracing-for-agents.md)):

```python
u = response.usage
hit_rate = u.cache_read_input_tokens / max(
    1, u.cache_read_input_tokens + u.cache_creation_input_tokens + u.input_tokens
)
```

Interpretation:

| Symptom | Likely cause |
|---|---|
| All three fields show only `input_tokens`, no cache fields | Prefix below the minimum length, or no breakpoint set |
| `cache_creation_input_tokens` large on **every** call | Prefix changes each call (timestamp, reordered tools, changing history) or entry expires between calls |
| Creation on first call, reads afterward, then creation again after idle gaps | Lifetime too short for your traffic gaps |
| Reads good, but `input_tokens` large | Breakpoint is too early; move it to the end of the stable content |
| Parallel requests all write | Cache becomes available only after the first response starts; send one request first, then fan out |

The last row matters for multi-agent fan-out ([Lesson 009](009-multi-agent-and-subagents.md)): if an orchestrator launches ten subagents with the same prefix simultaneously, none can read an entry that does not exist yet. Warm the cache with one call, then parallelize.

### Caching is not a security or correctness feature

Cached content is scoped to your organization or workspace and does not change model behavior. It does not replace retrieval ([Lesson 015](015-rag-and-citations.md)) and does not make the API stateful.

## Common exam traps

- **"Caching reduces output cost."** It affects input tokens only.
- **Adding more breakpoints is always better.** The number is limited, and each should sit at a real boundary where change rate differs.
- **Reordering or dynamically filtering tools per request.** This invalidates the whole cache, because tools come first in the prefix.
- **Assuming the cache is shared across models or workspaces.** It is not.
- **Fanning out parallel calls before the cache exists.** All of them pay the write.
- **Thinking one reuse is not worth the write premium.** With typical multipliers, a single read within the lifetime already wins; the real risk is expiry.
- **Putting the breakpoint on a block that varies.** A breakpoint after volatile content is useless; place it at the end of the stable part.
- **Treating cache hits as guaranteed.** They are an optimization; design so correctness never depends on a hit.

## Practice questions

1. A chat app places a breakpoint on the system prompt only. Conversations reach 30 turns and costs still grow quickly. What change gives the most improvement?
2. A team's agent selects a different subset of 8 of its 40 tools on every request to "reduce tokens". Cache reads are near zero. Explain and propose a fix.
3. An orchestrator starts 12 subagents at the same moment, all sharing a 20,000-token prefix. The usage logs show 12 cache writes. What is the cause and the fix?
4. Requests arrive every 20 minutes, each with the same large prefix. The default lifetime is about 5 minutes. Is caching worthwhile, and what option would you evaluate?

<details>
<summary>Answers</summary>

1. Add a moving breakpoint on the last block of the latest message so each turn reads all earlier turns from cache and only new content is processed. Keep the system-prompt breakpoint too.
2. Tools are the first part of the prefix, so changing the tool set invalidates everything after it on every request. Keep a stable full tool list (cached) and guide selection with instructions or other means; accept the tokens at the cheap read rate.
3. The entry does not exist until the first request has begun processing, so concurrent requests cannot read it and each writes. Send one request first to warm the cache, then launch the rest.
4. With the default lifetime the entry expires between calls, so every call pays the write premium with no reads. Evaluate the longer-lifetime option (higher write price, repaid if it turns writes into reads) and compare against uncached cost using the break-even formula.

</details>

## Key takeaways

- Place breakpoints at boundaries of different change rates, with a moving one at the end of the conversation.
- Invalidation cascades: tools, then system, then messages. Stable tools and stable serialization protect the whole cache.
- One read within the lifetime already beats no caching; expiry before reuse is the real risk.
- Pick the lifetime from your traffic gaps, and warm the cache before parallel fan-out.
- Log `cache_read_input_tokens` and `cache_creation_input_tokens` to compute a hit rate and diagnose problems.
- Rewriting history (trimming or summarizing) resets the cache, so compact in infrequent big steps.
