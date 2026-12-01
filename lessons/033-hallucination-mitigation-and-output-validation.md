# Output Reliability: Reducing Hallucinations, Validating Structured Output, and Handling Refusals

## What you will learn

- Why Claude sometimes states false things confidently, and which prompt and architecture levers reduce it
- How to ground answers with quotes, citations, and explicit "I don't know" permission
- How to validate structured output and build a repair-or-escalate loop
- How to handle refusals and truncated output (`stop_reason`) correctly
- How to choose the right defense for each failure type

## Explanation

A language model generates plausible text. When the needed fact is missing from its context, it may fill the gap with something plausible but wrong (a **hallucination**). You cannot remove this risk with one setting. You reduce it in layers.

### Layer 1: Give permission to not know

Models tend to answer when asked. State the escape hatch in the prompt:

```text
Answer using only the documents in <docs>. If the documents do not
contain the answer, reply exactly: "Not found in the provided documents."
```

### Layer 2: Ground the answer in the source

- **Quote first, answer second.** For long documents, ask Claude to extract relevant quotes into `<quotes>` tags, then answer based only on those quotes. If no quote exists, it has no basis to answer.
- **Use citations.** The citations feature returns pointers to the exact source passages (lesson 015), so a user or a checker can verify each claim.
- **Put documents before the question** and keep them in context, rather than relying on the model's memory of facts.
- **Use tools for facts that change or must be exact** (prices, balances, dates, math). Do not ask the model to recall them.

### Layer 3: Verify after generation

- **Self-check pass.** A second call (or a cheaper model) receives the answer plus the sources and lists any claim not supported by the sources.
- **Programmatic checks.** Does the quoted string actually appear in the source? Does the cited ID exist in your database? These checks are cheap and deterministic.
- **Best-of-N / consistency.** Ask several times; disagreement signals low confidence. This costs more, so reserve it for high-stakes answers.

### Validating structured output

Downstream code needs valid data, not data that merely looks right. Two kinds of failure exist:

| Failure | Example | Defense |
|---|---|---|
| **Syntax** | Invalid JSON, missing field, wrong type | Forced tool use with an input schema, or schema-constrained output; parse with a schema validator |
| **Semantics** | Valid JSON but `"total": 40` when line items sum to 45 | Business-rule validation in your code; cross-check against the source |

Schema enforcement guarantees shape, **not truth**. A valid object can still contain a wrong value.

A standard repair loop:

```python
for attempt in range(3):
    resp = client.messages.create(...)          # forced tool use
    data = resp.content[0].input
    errors = validate(data)                     # schema + business rules
    if not errors:
        return data
    messages += [
        {"role": "assistant", "content": resp.content},
        {"role": "user", "content": [{
            "type": "tool_result",
            "tool_use_id": resp.content[0].id,
            "content": f"Fix these problems: {errors}",
            "is_error": True,
        }]},
    ]
escalate_to_human(...)   # bounded retries, then a safe fallback
```

Key points: feed the **specific error** back, **bound** the retries, and have a **fallback** (human review queue) rather than looping forever or accepting bad data.

### Handle `stop_reason` before trusting output

| `stop_reason` | Meaning | Action |
|---|---|---|
| `end_turn` | Finished normally | Validate and use |
| `max_tokens` | Output was cut off, so JSON may be incomplete | Raise the limit or shorten the task; never parse the partial output as complete |
| `tool_use` | Claude wants a tool run | Run it and continue the loop |
| `refusal` | Claude declined for safety reasons | Do not retry the same request unchanged; show a graceful message or route to review |

A refusal is a signal, not a transient error. Retrying identical input in a loop wastes money and will usually fail again. Refusals and truncations are different from 429/529 errors, which are retried with backoff (lesson 016).

### Choosing the defense

- Wrong or invented **facts** -> grounding, citations, tools, "say you don't know".
- Wrong **format** -> schema enforcement plus validation and repair.
- Wrong **values in a correct format** -> business-rule checks and source cross-checks.
- **High stakes** (legal, medical, financial) -> add human review (lesson 020) on top; no prompt makes the model infallible.
- **Regression over time** -> add failing cases to your eval suite (lesson 007).

## Common exam traps

- **"Set temperature to 0 to eliminate hallucinations."** Lower temperature reduces variation, not wrong facts. The model can be consistently wrong.
- **"A strict JSON schema guarantees correct data."** It guarantees shape only. Semantic validation is still your job.
- **Unbounded retry loops.** Correct designs cap attempts and escalate.
- **Parsing output when `stop_reason` is `max_tokens`.** The result may be truncated.
- **Retrying a refusal as if it were a rate limit.**
- **Relying on model memory for exact, current facts** when a tool or retrieval step is available.
- **Skipping the "I don't know" instruction** and then blaming the model for guessing.

## Practice questions

<details>
<summary>Show questions and answers</summary>

**Q1.** A legal-research assistant occasionally cites case details that are not in the supplied documents. Which change is MOST effective?

A) Lower temperature to 0
B) Instruct Claude to extract supporting quotes first, answer only from them, and say "not found" otherwise
C) Use a larger `max_tokens`
D) Remove the documents and rely on training knowledge

**Answer: B.** Quote-first grounding plus an explicit escape hatch ties claims to the source. A only reduces variation, C is unrelated, D makes it worse.

**Q2.** Your extraction pipeline uses forced tool use with a JSON schema. Outputs always parse, but invoices sometimes have a `total` that does not equal the sum of line items. What should you add?

A) A stricter JSON schema only
B) Business-rule validation in code, with a bounded repair loop that returns the specific error and escalates to human review after repeated failures
C) Retry forever until the numbers match
D) Switch to free-text output

**Answer: B.** The failure is semantic, which schemas cannot catch. Feed the specific error back, cap retries, and keep a fallback.

**Q3.** A response arrives with `stop_reason: "max_tokens"` and the JSON ends mid-object. What is the correct handling?

A) Parse what you can and continue
B) Treat it as incomplete: raise the limit, reduce the output size, or split the task, then retry
C) Treat it as a refusal and show an error to the user
D) Retry with exponential backoff, unchanged

**Answer: B.** Truncated output must not be treated as complete. Backoff (D) addresses rate limits, not length limits, and the same request would truncate again.

</details>

## Key takeaways

- Hallucination is reduced in layers: permission to say "I don't know", grounding with quotes and citations, tools for exact facts, then verification.
- Schemas guarantee shape, not truth; validate meaning with business rules and source checks.
- Repair loops return specific errors, are bounded, and end in a fallback or human review.
- Always check `stop_reason`: `max_tokens` means truncated, `refusal` means do not blindly retry.
- Temperature is not a truthfulness control, and high-stakes outputs still need human review.
