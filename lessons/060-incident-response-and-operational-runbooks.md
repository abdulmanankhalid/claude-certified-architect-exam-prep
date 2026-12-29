# Incident Response for Claude Applications: Detection, Kill Switches, Mitigation, and Postmortems

## What you will learn

- How LLM application incidents differ from classic outages (quality can fail while everything returns HTTP 200)
- Which signals detect an incident early, and how to set alert thresholds
- The mitigation toolbox: kill switches, feature flags, rollback, fallback, and degraded modes
- How to run an incident in order: stabilize first, diagnose second
- How to write a blameless postmortem that ends in a new eval case

## Why LLM incidents are different

A classic outage is loud: errors, timeouts, a red dashboard. A Claude application can fail **silently**. The API returns 200, latency is normal, and the answers are wrong, unsafe, or too expensive. So incident response for LLM apps needs quality, safety, and cost signals as well as availability signals.

| Incident type | Example | Typical signal |
|---|---|---|
| Availability | 529 overloaded errors, rate limits | Error rate, retry rate |
| Quality | A prompt change makes answers worse | Online eval score, thumbs-down rate |
| Safety | Prompt injection leaks data, harmful output | Guardrail trigger rate, user reports |
| Cost | An agent loop runs away | Tokens per request, spend per hour |
| Drift | Upstream model or data changes behavior | Eval scores on a fixed canary set |

## Step 1: Detect

Alert on rates and trends, not on single events.

- **Golden canary set**: a small fixed set of prompts run on a schedule (for example every 15 minutes) against production config. A score drop flags silent quality regressions.
- **Sampled online grading**: an LLM judge scores a small percentage of live traffic (see lesson 041).
- **Cost and loop signals**: tokens per request p95, tool calls per session, spend per tenant per hour (see lesson 036).
- **Safety signals**: guardrail block rate, refusal rate, output-filter hits.
- **Provider signals**: 429/529 rates, `stop_reason` distribution (a jump in `max_tokens` means truncated answers).

```python
# Alert rule sketch: compare to a rolling baseline, not a fixed number
if canary_score < baseline - 0.10 or refusal_rate > 3 * baseline_refusal:
    page_oncall("LLM quality regression", release=current_release_id)
```

Tag every request with the **release id** (prompt version, model id, tool set, config hash). Without it you cannot tell which change caused the incident (see lessons 021 and 039).

## Step 2: Mitigate before you diagnose

The first goal is to stop the harm, not to find the root cause. Prepare these levers **before** you need them.

1. **Kill switch**: a runtime flag that disables a risky capability (a tool, an agent, a whole feature) without a deploy. Example: turn off the `send_email` tool but keep read-only features working.
2. **Rollback**: prompts, model ids, and tool definitions are versioned, so reverting is a config change, not a code build. Pinned model ids (lesson 027) make rollback predictable.
3. **Fallback model or provider path**: for availability incidents, route to another model or cloud platform (lessons 024 and 058).
4. **Degraded mode**: serve a safe subset, for example read-only mode, cached answers, or "human will follow up" handoff (lesson 045).
5. **Throttle or quarantine**: cap one tenant or one session that is burning budget or attacking the system (lesson 037).
6. **Credential rotation**: if an agent may have leaked a secret, rotate it right away (lesson 035).

```python
def handle_request(req):
    flags = feature_flags.get(req.tenant)
    tools = [t for t in ALL_TOOLS if flags.tool_enabled(t.name)]   # kill switch per tool
    model = flags.model_override or PINNED_MODEL                   # rollback / fallback lever
    if flags.read_only_mode:
        tools = [t for t in tools if t.read_only]                  # degraded mode
    return run_agent(req, model=model, tools=tools)
```

Rule of thumb: the lever should be reachable by the on-call person in under a few minutes, with no code review and no redeploy.

## Step 3: Diagnose

Use the traces you already collect.

1. Find the **first bad time** on the dashboard and list what changed then: prompt version, model alias, tool schema, retrieval index, traffic mix.
2. Pull a handful of failing traces and read the full trajectory: system prompt, tool calls, tool results, `stop_reason`.
3. Reproduce with recorded inputs (record/replay, lesson 052). Do **not** debug only on live traffic.
4. Form one hypothesis, change one thing, re-run the canary set.

Common root causes: a floating model alias moved, a prompt edit, a tool returned a new field or large payload, a retrieval index was rebuilt, context grew until older instructions were trimmed, or a new attack pattern appeared.

## Step 4: Communicate and recover

- Declare severity and an owner. State user impact in plain words.
- If bad outputs reached users (wrong refunds, leaked data), plan **remediation**: identify affected sessions through logs, notify as policy and law require (lesson 040), and fix the data.
- Re-enable features gradually: canary percentage first, watching the same signals that fired the alert.

## Step 5: Postmortem that closes the loop

A blameless postmortem answers: what happened, how was it detected, why was detection not faster, what mitigated it, what is the root cause, and what prevents recurrence.

The most important LLM-specific action item: **turn the incident into a regression test**. Add the failing inputs to the eval set and the canary set, so a future prompt or model change cannot reintroduce it (lesson 046). Also check whether a missing alert, missing kill switch, or missing release tag slowed the response.

## Example timeline

1. 09:10 Canary score drops from 0.92 to 0.71 and pages on-call.
2. 09:14 Release tag shows prompt v43 went out at 09:00. On-call rolls back to v42 via config.
3. 09:18 Canary recovers to 0.91. Impact window: 18 minutes, with sampled traffic estimating 400 affected answers.
4. Next day: v43 diff reviewed, 25 failing cases added to the regression suite, and the rollout process now includes a 5% canary stage.

## Common exam traps

- **"Check HTTP status codes and latency; if fine, the system is healthy."** Wrong. Quality, safety, and cost failures return 200.
- **Diagnosing before mitigating.** Stop the harm first (kill switch, rollback), then investigate.
- **A kill switch that needs a code deploy.** It must be a runtime flag.
- **Floating model aliases without release tracking.** Behavior can change with no deploy on your side, and you cannot tell which version served a bad answer.
- **Retrying harder during a provider outage.** Aggressive retries worsen overload; use backoff, circuit breakers, and fallback (lesson 016).
- **Postmortem ends with "be more careful".** Good action items are alerts, flags, evals, and process changes.
- **Debugging only on live traffic.** Reproduce with recorded inputs.

## Practice questions

<details>
<summary>Question 1: Support users report wrong answers, but dashboards show 0.1% errors and normal latency. What is the most likely detection gap, and what do you add?</summary>

**Answer:** The system monitors availability only. Quality failures return HTTP 200. Add a scheduled golden canary eval set, sampled online grading with a judge, and user feedback signals (thumbs-down rate), all tagged by release id and alerting against a rolling baseline.
</details>

<details>
<summary>Question 2: An agent with an email-sending tool starts sending malformed messages after a prompt release. What should on-call do first?</summary>

**Answer:** Mitigate: disable the `send_email` tool with the runtime kill switch (or roll back the prompt version via config). Keep read-only features running if possible. Only then diagnose using traces and the release diff, identify affected recipients from logs for remediation, and later add the failing cases to the eval suite.
</details>

<details>
<summary>Question 3: Which postmortem action item is most specific to an LLM application?</summary>

**Answer:** Adding the incident's failing inputs to the regression eval set and canary set, so future prompt, model, or tool changes are tested against it. Generic items such as "review changes more carefully" do not prevent recurrence.
</details>

## Key takeaways

- LLM apps fail silently, so monitor quality, safety, and cost as well as availability.
- Tag every request with a release id (prompt, model, tools, config) so you can link incidents to changes.
- Build levers in advance: kill switches, rollback, fallback, degraded mode, throttling. They must work without a deploy.
- Mitigate first, diagnose second, using traces and replayed inputs.
- Re-enable gradually with canaries.
- Every postmortem should produce a new eval case plus a detection or tooling improvement.
