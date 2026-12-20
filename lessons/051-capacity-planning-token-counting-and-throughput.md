# Capacity Planning: Token Counting, Rate-Limit Math, and Throughput Design

## What you will learn

- How to estimate token usage *before* sending a request, using token counting instead of guessing from characters
- How to turn traffic forecasts into requests-per-minute and tokens-per-minute requirements
- Why prompt caching, `max_tokens`, and batching change your effective rate-limit headroom
- How to design for bursts: queues, concurrency caps, backoff, and load shedding
- Exam traps around "we have a rate limit, so just retry" thinking

## Explanation

Lesson 016 covered *reacting* to errors (429s, retries, degradation). Lesson 036 covered *spend* governance. This lesson is about **planning ahead**: will the system survive its expected load, and how do you prove it before launch?

### 1. Count tokens, don't guess

Rate limits, cost, and the context window are all measured in **tokens**, not characters or words. Tokenization differs between models, so a rule of thumb ("4 characters per token") is only a rough estimate and is worse for code, non-English text, and JSON.

Anthropic provides a **token counting endpoint** that accepts the same shape as a Messages request (system prompt, messages, tools, images, documents) and returns the input token count without running the model.

```python
count = client.messages.count_tokens(
    model="claude-sonnet-5-5",
    system=SYSTEM_PROMPT,
    tools=TOOLS,
    messages=[{"role": "user", "content": user_text}],
)
print(count.input_tokens)
```

Use it to:

- Reject or trim oversized inputs *before* they fail at the API
- Budget a context window (lesson 010) with real numbers, including tool definitions, which are easy to forget
- Measure the real size of your fixed prefix (system prompt + tools) to decide if caching pays off (lesson 034)

Remember the counting endpoint gives **input** tokens only. Output tokens are known only after generation (see the `usage` field in the response).

### 2. From traffic forecast to required limits

Work from the numbers, in this order:

1. **Peak requests per minute (RPM)**: peak users x requests per user per minute. For agents, multiply by *model calls per task*, since each loop iteration is one request (lesson 004).
2. **Input tokens per request**: measured with token counting, averaged *and* p95. In agents, input grows each turn as history accumulates.
3. **Output tokens per request**: from real `usage` data.
4. **Tokens per minute (TPM)** = RPM x tokens per request, separately for input and output.

Example: 200 concurrent support chats at peak, one message per minute each, each chat turn averaging 6 model calls (tool loop), 8,000 input and 500 output tokens per call:

- RPM = 200 x 6 = 1,200
- Input TPM = 1,200 x 8,000 = 9.6 million
- Output TPM = 1,200 x 500 = 600,000

Compare these with the limits on your account tier. Limits are enforced per model class and are typically separate for RPM, input tokens per minute, and output tokens per minute. **You are throttled by whichever you hit first.** Check your current limits in the Console and the rate-limit response headers rather than memorizing numbers; they change by usage tier.

### 3. Things that change your effective headroom

- **Prompt caching**: for current models, cache-read tokens generally do not count toward the input-tokens-per-minute limit the way uncached tokens do (verify for your model in the docs). A well-cached 7,000-token prefix can make the same traffic fit under a limit that uncached traffic would blow through. This is a capacity feature, not only a cost feature.
- **`max_tokens`**: the API may estimate output usage from `max_tokens` when admitting a request, so setting it to a huge value "just in case" can consume more output headroom than the response really uses. Set it to a realistic ceiling.
- **Batch API** (lesson 030): batch traffic has its own, separate limits and does not compete with your real-time quota in the same way, so move non-urgent work (nightly evals, backfills) there.
- **Model choice** (lesson 011): limits are per model class. Routing simple classification to a smaller model both cuts cost and frees quota on the larger one.
- **Shared keys**: all workloads in one organization/workspace share the limit unless you split them. An offline eval job can starve production. Use separate **workspaces** with their own limits to isolate (ties to lesson 037 and 036).

### 4. Designing for bursts

Average load is rarely the problem; peaks are. Common design:

```text
clients -> admission control -> priority queue -> worker pool (max N concurrent) -> API
                |                                      |
          shed / "try later"                    backoff + jitter on 429
```

- **Concurrency cap**: size N so that `N x (calls per second per worker)` stays under RPM, and in-flight tokens stay under TPM. A cap prevents your own retries from creating a thundering herd.
- **Priority queue**: interactive traffic first, background jobs last. Background jobs should be pausable.
- **Honor `retry-after`**: when you get a 429, wait at least the indicated time, plus jitter. Retrying immediately makes it worse.
- **Load shedding**: when the queue is too long, fail fast with a clear message or degrade (smaller model, shorter answer, cached answer) instead of letting latency grow without bound.
- **Streaming** (lesson 011) improves perceived latency but does not reduce token usage.

### 5. Prove it: load test and monitor

- **Load test** with realistic prompts (real token sizes and tool loops), not a tiny "hello" prompt. Ramp to 1.5x to 2x forecast peak and watch 429 rate, p95/p99 latency, and queue depth.
- **Monitor** utilization versus limits, using the rate-limit headers returned on responses, plus your own traces (lesson 021). Alert at around 70-80% of a limit so you can request an increase *before* an incident.
- **Request limit increases early**: they take time, and they are a business process, not a code fix.
- **Re-forecast after every change** that grows tokens per request: a longer system prompt, more tools, bigger retrieved context, or a new agent step all raise TPM.

## Common exam traps

- **"Just retry on 429."** Retries do not create capacity. Under sustained overload they amplify it. The answer involves capacity planning, queues, caps, backoff with jitter, and shedding.
- **Estimating tokens by character count** when an exact token counting endpoint exists.
- **Forgetting that agent loops multiply requests.** One user action is many API calls, and input grows each turn.
- **Ignoring tool definitions and system prompt** when counting input tokens.
- **Setting `max_tokens` to the maximum "to be safe".** It can waste output-rate headroom and invites runaway generations.
- **Assuming caching only saves money.** It can also relieve input-token rate limits.
- **Running evals and production on the same quota** with no isolation.
- **Treating the token count as including the output.** It does not.

## Practice questions

<details>
<summary>Question 1: A team's prompt includes a 3,000-token system prompt and 20 tool definitions. They estimate input size with `len(text) / 4` on the user message only and are surprised by context-limit errors. What should they do?</summary>

**Answer:** Use the token counting endpoint on the *full* request shape (system prompt, tools, message history, any images or documents), not an approximation on the user text alone. Tool definitions and the system prompt count as input tokens. Then trim, summarize, or cache based on real numbers.
</details>

<details>
<summary>Question 2: An agent averages 5 model calls per task. Product forecasts 120 tasks per minute at peak, with 10,000 input tokens per call. What are the RPM and input TPM requirements, and what two levers could reduce the input-token pressure without reducing traffic?</summary>

**Answer:** RPM = 120 x 5 = 600. Input TPM = 600 x 10,000 = 6 million. Levers: (1) prompt caching of the stable prefix, since cache reads generally count less toward input-token limits and also cut cost; (2) shrinking per-call input via context management (clearing old tool results, summarizing, trimming tool lists). Routing simpler steps to a smaller model with separate limits is another valid lever.
</details>

<details>
<summary>Question 3: During a product launch, an app hits sustained 429 errors. The current code retries immediately up to 5 times. Latency has exploded and the error rate is higher than before retries were added. What is the architectural fix?</summary>

**Answer:** Immediate retries add load while the system is already over its limit. Add admission control and a bounded worker pool (concurrency cap), respect `retry-after` with exponential backoff and jitter, prioritize interactive over background traffic, shed or degrade load when the queue is too long, and request a limit increase (planned from a forecast). Separate batch and eval workloads into their own workspace or the Batch API so they do not consume production quota.
</details>

## Key takeaways

- Count tokens with the real counting endpoint, over the whole request, not by guessing from characters.
- Capacity = forecast RPM and TPM (input and output separately), including agent-loop multiplication; the first limit you hit throttles you.
- Caching, realistic `max_tokens`, batching, model routing, and workspace isolation all raise your effective headroom.
- Handle bursts with concurrency caps, priority queues, backoff with jitter, and load shedding; retries alone are not a capacity strategy.
- Load test with realistic prompts, monitor utilization against limits, and ask for increases before you need them.
