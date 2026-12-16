# Production Feedback Loops: Turning User Signals and Failures into Evals and Improvements

## What you will learn

- Which production signals (explicit and implicit) tell you how a Claude app is really performing
- How to turn failed or flagged conversations into regression tests (the "data flywheel")
- How to sample, triage, and label production traffic without leaking private data
- How to ship improvements safely and verify they actually helped
- Which exam traps appear in "the app got worse after launch" scenarios

## Explanation

### 1. Offline evals are not enough

Lessons 007 and 031 cover pre-launch test sets. Real users ask things your test set never imagined. A production feedback loop closes the gap:

```
production traffic -> signals -> triage -> new eval cases -> fix -> gated rollout -> monitor
        ^                                                                          |
        +--------------------------------------------------------------------------+
```

Each turn of this loop makes the eval set more representative and the app better.

### 2. Collect signals

| Signal type | Examples | Notes |
|-------------|----------|-------|
| Explicit | Thumbs up/down, "report a problem", ratings | High quality but rare and biased toward strong opinions |
| Implicit | Regenerate clicks, user rephrases the same question, abandonment, escalation to human, copy/accept of output | Plentiful but noisy; validate against labels |
| Automated | Schema validation failures, tool errors, refusals, `stop_reason` of `max_tokens`, judge scores | Cheap and covers 100% of traffic |
| Business | Ticket resolution rate, edit distance of accepted drafts, cost per task | Closest to real value |

Attach every signal to a trace ID (lesson 021) plus the prompt version and model version (lessons 027, 039). Without that, you cannot tell which change caused a regression.

### 3. Sample and triage

You cannot read every conversation. Use a mix:

- **All flagged cases**: negative feedback, escalations, validation failures.
- **Random sample**: a small slice of unflagged traffic, so you find silent failures and can estimate the true error rate.
- **Judge-prioritized**: run an LLM judge (lesson 041) over everything and review the lowest-scoring items.

Label failures by root cause, not just "bad": retrieval miss, wrong tool, ambiguous prompt, missing policy, hallucination, tool outage. Counting root causes tells you what to fix first.

Privacy: redact PII before conversations enter review queues or eval sets, apply retention limits, and respect tenant boundaries (lessons 037, 040).

### 4. Promote failures into regression tests

```python
def promote_to_eval(trace, expected_behavior, root_cause):
    case = {
        "id": f"prod-{trace.id}",
        "input": redact(trace.messages),
        "expected": expected_behavior,   # a rubric or reference, written by a human
        "tags": [root_cause, "from-production"],
    }
    eval_set.add(case)
```

Rules of thumb:

- Write the *expected* behavior from a human review, never copy the model's bad answer as truth.
- Keep a **held-out** subset that you never tune prompts against, so you can detect overfitting to known failures.
- Tag cases by source so you can report "pass rate on production-derived cases" separately.

### 5. Fix at the right layer

| Root cause | Typical fix |
|------------|-------------|
| Vague or missing instruction | Prompt change, add examples |
| Wrong or missing context | Fix retrieval, chunking, or tool output |
| Tool misuse | Improve tool descriptions and schemas (lesson 019) |
| Rare high-stakes error | Add validation, approval gate, or human fallback (lesson 020) |
| Consistently too hard for the model | Stronger model or extended thinking for that route only |

Prompt edits are the cheapest, but not always correct. Changing the model or fine-tuning-style heavy fixes for a problem that is really bad retrieval wastes effort.

### 6. Ship and verify

1. Run the full eval set, including the new production-derived cases, and compare with the current version.
2. Roll out gradually (shadow, canary, or A/B), per lesson 039.
3. Watch the same signals that revealed the problem. The metric that triggered the fix must improve, and guardrail metrics (cost, latency, refusal rate) must not regress.
4. Keep the change only if the evidence supports it.

### 7. Beware feedback traps

- **Selection bias**: only angry users click thumbs-down; silent failures stay invisible. Sample randomly.
- **Sycophancy reward**: optimizing for thumbs-up can push the model to flatter rather than be correct.
- **Metric gaming**: a lower escalation rate may mean users give up, not that the bot got better.
- **Drift**: user behavior and upstream data change, so re-sample regularly even when nothing was deployed.

## Common exam traps

1. **"Our offline eval passes, so production must be fine."** Wrong: offline sets reflect past assumptions. Monitor production and feed failures back.
2. **Using only thumbs-down as the error rate.** It is biased and sparse. Combine with random sampling and automated checks.
3. **Adding the model's wrong output as the "expected" answer.** Expected behavior must come from human judgment or a verified source.
4. **Tuning against every production failure with no held-out set.** This overfits; keep unseen cases.
5. **Logging raw conversations into a shared eval set.** Redact PII and honor retention and tenancy rules.
6. **Shipping a fix to 100% of traffic because the new cases pass.** Gate rollout and check guardrail metrics.

## Practice questions

<details>
<summary>Question 1: A support bot has a 2% thumbs-down rate, yet the ticket-reopen rate is rising. What should the team do first?</summary>

Explicit feedback is sparse and biased, so it is probably missing silent failures. Pull a random sample of conversations (plus those linked to reopened tickets), review them, and label root causes. Then promote confirmed failures into the eval set.
</details>

<details>
<summary>Question 2: After a prompt fix, all new production-derived eval cases pass, but the older regression suite drops from 94% to 88%. Should it ship?</summary>

No. The fix improved the targeted cases but caused regressions elsewhere. Examine which older cases fail, refine the change, and re-run the full suite. Ship only when both new and existing cases hold, then roll out gradually.
</details>

<details>
<summary>Question 3: Why tag each logged signal with prompt version and model version?</summary>

So you can attribute a change in quality to a specific deployment, compare versions fairly, and roll back the right component. Without version tags, a metric shift cannot be traced to a cause.
</details>

## Key takeaways

- Production is the best source of eval cases; build a loop from signals to triage to regression tests to gated rollout.
- Combine explicit, implicit, and automated signals, and always add random sampling to catch silent failures.
- Label root causes and fix at the correct layer (prompt, retrieval, tools, guardrails, model).
- Expected answers come from humans or verified sources, with a held-out set to prevent overfitting.
- Redact PII, version everything, and confirm improvements with the same metrics that exposed the problem.
