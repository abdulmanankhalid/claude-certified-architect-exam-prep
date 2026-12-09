# Prompt Management in Production: Versioning, Regression Testing, and Safe Rollout

## What you will learn

- Why prompts, tool definitions, and model settings should be treated as versioned code, not strings pasted into a dashboard.
- How to build a regression suite that gates every prompt change (building on lessons 007 and 031).
- How to roll out a prompt change safely with shadow runs, canaries, and fast rollback.
- How prompt changes interact with prompt caching, model migration, and multi-tenant overrides.
- Which exam traps appear in prompt-lifecycle scenarios.

## Explanation

A production Claude app is defined by more than code. Its behavior comes from a **bundle**:

| Part of the bundle | Example |
|---|---|
| System prompt and templates | Role, rules, XML structure, few-shot examples |
| Tool definitions | Names, descriptions, JSON schemas |
| Model ID and parameters | `claude-sonnet-5-5`, `max_tokens`, `temperature`, thinking budget |
| Retrieval and post-processing | Chunking, top-k, output validators |

Changing **any** part can change behavior. A one-line edit to a tool description can alter which tool Claude picks. So version the whole bundle together.

### 1. Keep prompts in version control

```
prompts/
  support_agent/
    system.md          # the prompt text
    tools.json         # tool definitions
    config.yaml        # model, max_tokens, thinking budget
    CHANGELOG.md
```

Benefits: code review, `git blame` when quality drops, reproducible rollbacks, and one release ID you can log with every request (lesson 021):

```python
RELEASE = "support_agent@2026-12-09.2"   # git SHA or semver
resp = client.messages.create(
    model=cfg["model"], system=load("system.md"), tools=tools,
    messages=msgs, max_tokens=cfg["max_tokens"],
    metadata={"user_id": hashed_user_id},   # no PII
)
log.info("llm_call", release=RELEASE, request_id=resp._request_id)
```

Logging the release ID lets you tie a bad outcome to the exact prompt version that produced it.

### 2. Gate changes with a regression suite

Every prompt change runs through an offline eval before merge, just as code runs through unit tests:

1. **Golden set**: real, anonymized cases with expected outcomes or rubrics.
2. **Failure corpus**: every production bug becomes a permanent test case.
3. **Graders**: exact/schema checks first (cheap, deterministic), then an LLM judge for subjective quality, with human spot checks.
4. **Thresholds**: fail the CI job if pass rate drops by more than a set margin, or if any "must never" case fails (safety, PII, refusal rules).

```yaml
# CI job (sketch)
- run: python evals/run.py --release candidate --baseline main
- run: python evals/compare.py --max-regression 0.02 --must-pass safety
```

Because outputs are non-deterministic, run each case several times for agents and compare pass **rates**, not single outputs (lesson 031). Change **one thing at a time** so a regression has an obvious cause.

### 3. Roll out gradually

Offline evals miss real traffic. Add online stages:

| Stage | What happens | Catches |
|---|---|---|
| Shadow | Candidate runs on live inputs; output is logged, **not shown** | Crashes, cost and latency shifts, format breaks |
| Canary | 1 to 5% of traffic gets the candidate | User-visible quality, escalation rate |
| Ramp | 25%, 50%, 100% while watching metrics | Rare failures at scale |
| Rollback | Flip the release pointer back | Anything that slips through |

Make the active release a **config pointer** (a flag or alias), not something that needs a redeploy. Rollback must take seconds.

Choose rollout metrics before launch: task success, tool-error rate, refusal rate, average tokens, latency, cost per task, and human-escalation rate. Side effects need care: shadow runs of an agent must use **read-only or stubbed tools** so the candidate cannot send real emails or write real records.

### 4. Interactions to remember

- **Prompt caching (lesson 034)**: any edit to the cached prefix (system prompt, tools) invalidates the cache. Ramping a new version means two prefixes are warm at once, so expect a temporary rise in cache-write cost. Keep volatile content (dates, user data) after the last breakpoint.
- **Model migration (lesson 027)**: swapping the model is a prompt-bundle change. Run the same regression suite and rollout. Prompts tuned for one model may need adjusting for another.
- **Multi-tenant overrides (lesson 037)**: tenant-specific instructions should be layered on a versioned base prompt with their own tests, never copy-pasted forks that drift.
- **Prompt injection (lesson 008)**: treat user-editable prompt fragments as untrusted input, and keep trusted rules in the system prompt.
- **Pin versions**: a pinned model ID plus a pinned prompt release makes behavior changes attributable to something you did.

### 5. Prompt hygiene

- Prefer small, focused edits over rewrites; record **why** in the changelog.
- Avoid piling on "NEVER/ALWAYS" patches for each incident. Add a test case and fix the underlying instruction or example.
- Review prompts for contradictions after each patch. Long patched prompts often conflict with themselves.
- Keep secrets out of prompts. Anything in the prompt can leak via injection.

## Common exam traps

1. **"Edit the prompt in the console and ship."** No review, no tests, no rollback. The exam favors versioned, tested, gradual changes.
2. **Testing only the happy path.** A suite needs edge cases, adversarial inputs, and past failures.
3. **Judging a change from a few eyeballed outputs.** Use a representative eval set with metrics.
4. **Changing prompt, model, and tools in one release.** You cannot tell which change caused a regression.
5. **Shadow-testing an agent with live write tools.** Shadow means no real side effects.
6. **Forgetting cache invalidation.** Prompt edits reset the cache prefix, so cost and latency shift at release.
7. **Using an unpinned model alias in the bundle.** Behavior can change with no release on your side.
8. **Treating a passing offline eval as proof.** It lowers risk but does not replace canary monitoring.

## Practice questions

<details>
<summary>Q1. A team's support bot got worse after someone tweaked a tool description and bumped the model in the same deploy. What process failure is this, and how do you fix it?</summary>

Two changes shipped in one release with no isolating test, so the cause cannot be attributed. Fix: version the full bundle (prompt, tools, model, params), change one variable per release, and run the regression suite against a baseline before each rollout.
</details>

<details>
<summary>Q2. You want to test a new agent prompt on live traffic without affecting users. What do you do, and what precaution applies to tools?</summary>

Run a shadow deployment: send the candidate the same live inputs, log its outputs, and do not show them to users. Give the shadow agent read-only or stubbed tools so it cannot perform real side effects like sending messages or writing records. Compare quality, cost, and latency with the production release, then move to a small canary.
</details>

<details>
<summary>Q3. After releasing a new system prompt, cache hit rate drops and cost spikes for an hour, then recovers. Is this a bug?</summary>

No. Changing the system prompt changes the cached prefix, so the first requests write the new cache entry, and during a ramp both versions have separate prefixes. It recovers once the new prefix is warm. To reduce impact, ramp deliberately, keep stable content first and volatile content after the final breakpoint, and plan for the temporary cache-write cost.
</details>

## Key takeaways

- A prompt bundle (prompt, tools, model, parameters) is code: version it, review it, and log the release ID with every call.
- Gate changes with a regression suite built from golden cases and past failures, scored on pass rates.
- Roll out in stages (shadow, canary, ramp) with rollback as a config flip.
- Change one thing at a time, and keep shadow runs free of real side effects.
- Remember cache invalidation, model pinning, and tenant overrides when releasing prompt changes.
