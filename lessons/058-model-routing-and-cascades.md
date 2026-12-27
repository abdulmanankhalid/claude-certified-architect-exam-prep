# Model Routing and Cascades: Sending Each Request to the Right Model

## What you will learn

- The difference between static routing, classifier routing, and cascades (try cheap, escalate if needed)
- How to pick an escalation signal: validation failure, confidence, self-check, or tool outcome
- How to measure a router with cost-per-success, not just accuracy or price
- How to keep prompts, caching, and evals working across several models
- The traps: hidden quality loss, double-paying on escalation, and cache fragmentation

## Explanation

Lesson 011 covered choosing a model for a workload. This lesson is about choosing **per request**, at runtime. Claude comes in tiers (for example Haiku for speed and cost, Sonnet for balance, Opus for the hardest reasoning). Most traffic is easy. A **router** sends easy requests to a small model and hard ones to a large model, so you pay for capability only where it matters.

### Three routing designs

| Design | How it works | Best when |
|---|---|---|
| **Static routing** | Fixed rule by task type or feature (`summarize` -> small, `plan` -> large) | Task types are known up front |
| **Classifier routing** | A cheap model (or rules) labels difficulty first, then you dispatch | Difficulty varies inside one task type |
| **Cascade** | Call the small model first, check the result, escalate to a bigger model only on failure | You can cheaply verify an answer |

```python
def route(task):
    if task.kind in {"extract_fields", "tag", "translate"}:
        return "small"
    if task.kind in {"plan", "multi_file_refactor"}:
        return "large"
    return "medium"
```

### Cascades and the escalation signal

A cascade is only as good as its **signal** that the cheap answer is not good enough. Ranked from most to least reliable:

1. **Deterministic validation**: JSON schema fails, a unit test fails, a SQL query errors, a required citation is missing. Cheap and objective.
2. **Tool or environment outcome**: the agent's step did not reach its goal.
3. **Self-check or judge call**: a second small call grades the answer (see lesson 041 for judge bias).
4. **Self-reported confidence**: the model says "I am 60% sure". Least reliable, because stated confidence is poorly calibrated. Use it only after you have calibrated against labelled data (lesson 043).

```python
def answer(task):
    r = call(model="small", task=task)
    if validate(r):               # deterministic check first
        return r
    return call(model="large", task=task)   # escalate once, not in a loop
```

Escalate **once** with a bounded number of tiers. An unbounded cascade is a cost-runaway risk (lesson 036).

### The economics: cost per success

Compare designs on **expected cost per successful result**, not price per token.

Suppose small costs 1 unit, large costs 10, the small model succeeds 80% of the time, and your check is free:

- Always large: 10 per request.
- Cascade: 1 + 0.2 x 10 = **3** per request, with the same final quality if the check is reliable.

If the small model only succeeds 20% of the time, the cascade costs 1 + 0.8 x 10 = 9 and adds latency, so it barely helps. Cascades also add **latency** on escalated requests (two sequential calls), so they suit batch and background work better than tight interactive budgets. For interactive cases, a classifier route up front avoids the double call.

### Keeping several models healthy

- **Prompts are per model.** A prompt tuned on one tier may behave differently on another. Run your eval suite (lesson 007) on every model in the route, and re-run on every version change (lesson 027).
- **Caches are per model.** Prompt caching (lessons 003, 034) does not carry across models, so splitting traffic dilutes cache hits. Route by stable features so a given conversation stays on one model; do not switch models mid-conversation unless you accept a cache miss.
- **Feature parity.** Check that every routed model supports the features you use (tools, vision, extended thinking, context length).
- **Log the route.** Record chosen model, reason, and escalation in traces (lesson 021) so you can audit quality and cost per branch.

### Evaluating the router itself

Build a labelled set and measure:

- **Quality at each tier** on the cases the router sent there.
- **Misroutes down**: hard cases sent to the small model (silent quality loss, the costly error).
- **Misroutes up**: easy cases sent to the large model (wasted money, visible only in cost).
- **Cost per success** and **p95 latency** overall.

Tune the router to protect quality first: when unsure, route up.

### Routing is also for resilience

The same machinery gives failover: on repeated overload errors (lesson 016) route to another tier or provider platform (lesson 024). Treat this as a separate path with its own evals, since quality may differ.

## Common exam traps

- **Judging a router by price per token.** The right metric is cost per successful outcome.
- **Trusting self-reported confidence as the escalation trigger.** Prefer deterministic checks; calibrate confidence before use.
- **Unbounded escalation loops.** Cap tiers and attempts.
- **Switching models mid-conversation and expecting cache hits.** Caches are per model.
- **Assuming a prompt moves between tiers unchanged.** Re-evaluate per model.
- **Using a cascade for latency-critical flows.** Escalated requests pay for two sequential calls.
- **Using a large model as the router.** If the classifier costs as much as the work, savings vanish.

## Practice questions

<details>
<summary>Question 1: A cascade sends every request to a small model first. The small model passes validation only 15% of the time. Is the cascade a good idea?</summary>

Probably not. With a 15% pass rate, 85% of requests pay for both calls, so cost is near the small model's price plus almost the full large-model price, and latency doubles. Route those task types directly to the large model, or use a classifier to separate the easy 15% first.
</details>

<details>
<summary>Question 2: Which is the best escalation signal for a pipeline that extracts invoice data into a JSON schema?</summary>

Deterministic validation: schema conformance plus checks such as line items summing to the total. It is objective and nearly free. Self-reported confidence is the weakest option unless calibrated against labelled data.
</details>

<details>
<summary>Question 3: Your team routes a long support chat to a small model for early turns and to a large model for later turns. Cache hit rate and cost both worsen. Why, and what is the fix?</summary>

Prompt caches are per model, so each switch re-processes the shared prefix at full price and writes a new cache entry. Fix: pick the model per conversation (or per task) using stable features and keep it fixed, or accept the switch only when the quality gain justifies the cache miss.
</details>

## Key takeaways

- Routing options: static by task type, classifier by difficulty, or cascade with verification.
- A cascade needs a reliable, cheap escalation signal; deterministic checks beat self-reported confidence.
- Measure cost per success and misroutes, and when unsure route up.
- Bound escalation to avoid runaway cost, and expect extra latency on escalated requests.
- Prompts, evals, and caches are per model, so test every route and avoid mid-conversation switches.
