# Evaluating Agents: Outcomes, Trajectories, Non-Determinism, and Reliability

## What you will learn

- Why agents need different evals than single-prompt apps (multi-step, stateful, non-deterministic).
- How to grade the outcome (final state) separately from the trajectory (the path).
- How to use pass@k and pass^k to measure capability vs. reliability.
- How to build safe, reproducible eval environments with mocked or sandboxed tools.
- How to turn production traces into a regression suite.

## Explanation

Lesson 007 introduced test sets and graders. Agents add three problems: many steps where errors compound, side effects on the world, and run-to-run variation.

### 1. Grade the outcome first

Ask: did the task end in the right state? For a refund agent, check the database: is the refund recorded once, for the right amount? Do not grade only the final chat message. An agent can say "Done!" and have done nothing, or do the right thing and word it badly.

```python
def grade_outcome(env):
    refund = env.db.get_refund(order_id="A123")
    return refund is not None and refund.amount == 49.99 and env.db.refund_count("A123") == 1
```

Prefer code-based graders on final state. Use an LLM judge only for fuzzy qualities (tone, helpfulness) with a clear rubric.

### 2. Grade the trajectory second

The trajectory is the ordered list of tool calls and results. Check it for:

- **Required steps**: did it verify the customer before refunding?
- **Forbidden actions**: did it call `delete_*` or touch other customers' data?
- **Efficiency**: number of turns, tokens, and tool calls versus a budget.
- **Tool-argument correctness**: right IDs, right formats.

Do not require one exact sequence. Several valid paths usually exist, and over-strict trajectory matching fails good agents. Assert constraints ("lookup happens before refund", "no more than 10 calls"), not a full script.

### 3. Non-determinism: pass@k vs. pass^k

The same task can succeed on one run and fail on another. Run each task several times (k trials).

- **pass@k**: succeeds in at least one of k tries. Measures capability. Fine when a human or verifier picks the best attempt.
- **pass^k**: succeeds in all k tries. Measures reliability. Use it for autonomous, customer-facing agents.

An agent with a 90% per-run success rate has pass^5 of about 0.9^5 = 59%. Reliability drops fast, so report it when users will not retry.

### 4. Isolated, reproducible environments

- Run each trial in a fresh sandbox or database snapshot so trials do not contaminate each other.
- Mock or sandbox tools with side effects (email, payments). Never point evals at production.
- Make mocks realistic, including errors, timeouts, and empty results, so you test recovery.
- Pin the model version and record prompts, tool definitions, and settings with each result (see lessons 021 and 027).

### 5. Diagnose failures by category

When a task fails, read the transcript and label the cause:

| Cause | Typical fix |
|---|---|
| Wrong tool chosen | Improve tool descriptions (lesson 019) |
| Right tool, bad arguments | Add schema constraints and examples |
| Gave up or looped | Better error messages, turn limit, prompt guidance |
| Grader bug (agent was actually right) | Fix the grader |
| Ambiguous task | Fix the task or accept multiple outcomes |

Check graders too. A suspiciously low score often means a broken eval, not a broken agent.

### 6. Build the suite from real traces

Start small, with 20 to 50 tasks drawn from real usage and observed failures. Every production incident becomes a new test case. Keep two sets:

- **Capability evals**: hard tasks with low pass rates, to measure progress.
- **Regression evals**: tasks that should pass nearly 100%, run on every prompt, tool, or model change, for example in CI.

Add human review of sampled transcripts periodically. Automated scores alone miss problems you did not think to grade.

## Common exam traps

- Grading only the final text answer instead of the resulting state.
- Requiring an exact tool-call sequence, which penalizes valid alternative paths.
- Running a task once and treating the result as the agent's success rate.
- Using pass@k to claim readiness for an autonomous agent where reliability (pass^k) matters.
- Running evals against production systems with real side effects.
- Letting trials share state, so one run's side effects change the next.
- Assuming a failed eval always means a bad agent. The grader or task may be wrong.
- Using the same set for tuning prompts and for final reporting, which overfits.

## Practice questions

1. An email-sending agent's eval checks only that the final reply says "Email sent." What is wrong, and what should be graded instead?
2. An agent passes a task 80% of the time per run. You need it to succeed on five independent customer requests in a row without retries. Which metric fits, and roughly what value should you expect?
3. A teammate wants to fail any trajectory that differs from a recorded "golden" sequence of tool calls. Give a better approach.

<details>
<summary>Answers</summary>

1. The message is not evidence that anything happened. Grade the outcome in a sandboxed mail service (was exactly one email sent, to the right recipient, with the right content?). Optionally also check the trajectory for required steps such as address validation.
2. pass^k (all trials succeed). With p = 0.8, 0.8^5 is about 33%, so the agent is not reliable enough without improvements or human oversight.
3. Assert constraints instead of an exact path: required steps occur in order (verify before act), forbidden actions never occur, and turn or token budgets hold. Grade the final state as the main signal, so valid alternative paths still pass.

</details>

## Key takeaways

- Grade outcome (final state) first, trajectory (constraints, efficiency) second.
- Run multiple trials. pass@k measures capability, pass^k measures reliability.
- Use isolated, mocked or sandboxed environments, never production.
- Classify failures from transcripts, and audit the graders too.
- Build the suite from real traces, and split capability from regression evals.
