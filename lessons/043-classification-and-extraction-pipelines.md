# Classification and Extraction Pipelines: Labels, Confidence, Thresholds, and Human Fallback

## What you will learn

- Why classification and extraction are the most common production uses of Claude, and how to design them
- How to force a closed label set with a tool schema and `tool_choice`
- How to handle uncertainty with an explicit "unknown" label, confidence signals, and thresholds
- How to route work: cheap model first, escalate or send to a human when unsure
- How to measure a pipeline with per-class precision and recall, not just accuracy

## Explanation

### Why this is its own design problem

Many real apps are not chatbots. They read a ticket, email, or invoice and produce a **label** (classification) or **fields** (extraction). The output is consumed by code, so it must be predictable. Earlier lessons gave the parts: structured output (012, 033), model choice (011), batching (030), evaluation (007), and human review (020). This lesson combines them into one pipeline.

### Step 1: Force a closed label set

Do not ask for free text and parse it. Define a tool whose input schema is the answer, and force Claude to call it.

```python
tools = [{
    "name": "record_triage",
    "description": "Record the triage result for a support ticket.",
    "input_schema": {
        "type": "object",
        "properties": {
            "category": {"type": "string",
                         "enum": ["billing", "bug", "feature_request", "account_access", "other"]},
            "urgency": {"type": "string", "enum": ["low", "normal", "high"]},
            "reason": {"type": "string", "description": "One sentence citing the ticket text."}
        },
        "required": ["category", "urgency", "reason"]
    }
}]

resp = client.messages.create(
    model=CHEAP_MODEL, max_tokens=300, tools=tools,
    tool_choice={"type": "tool", "name": "record_triage"},
    system="Classify support tickets. Use 'other' if no category clearly fits.",
    messages=[{"role": "user", "content": f"<ticket>{ticket}</ticket>"}],
)
result = next(b.input for b in resp.content if b.type == "tool_use")
```

Key points:
- `enum` limits the labels. `tool_choice` forcing a specific tool guarantees a tool call, so there is no prose to parse.
- Still validate in code. Schemas guide the model but your code should reject anything unexpected.
- Put the untrusted ticket in delimiters and treat it as data (lesson 008).
- Note: forcing a tool with `tool_choice` is not compatible with extended thinking (lesson 014). If you need reasoning, use a looser setting and validate.

### Step 2: Design labels well

Most accuracy problems are label problems, not model problems.

- Labels should be **mutually exclusive and collectively exhaustive**. Always include `other` or `unknown`.
- Write a one-line **definition** and a boundary rule for confusable pairs ("A refund request about a bug is `billing`").
- Add 2 to 5 **few-shot examples**, especially edge cases (lesson 012).
- Put the `reason` field **before** or alongside the label when accuracy matters; a short justification often helps, and it is useful for audits.
- Keep the list short. Thirty similar labels hurt accuracy. Use a two-stage hierarchy instead (coarse label, then fine label within it).

### Step 3: Handle uncertainty

Claude will always return *something* if the schema allows it. You must give it a way to say "I am not sure."

Options, from simplest to strongest:

| Technique | How | Caveat |
|---|---|---|
| `unknown` label | Add it to the enum, instruct when to use it | Cheap and effective; tune the instruction |
| Self-reported confidence | Add `confidence: low/medium/high` to the schema | Coarse and uncalibrated; do not treat as a probability |
| Agreement voting | Run N times (or two different models) and compare | Costs N times; good for high-stakes items |
| Judge or verifier pass | A second call checks the first result (lesson 041) | Adds latency and cost |

Important: a model's stated confidence is **not a calibrated probability**. Calibrate it empirically: on a labeled set, measure how often "high" confidence is actually correct, then choose thresholds from that data.

### Step 4: Route by confidence (the cascade)

```
ticket -> small model -> confident and valid? --yes--> auto-act
                              |
                              no
                              v
                      larger model -> confident? --yes--> auto-act
                              |
                              no
                              v
                        human review queue
```

- Most items are easy; the cheap model handles them (lesson 011).
- Hard or low-confidence items escalate. This keeps average cost low without lowering quality where it matters.
- The **action decides the threshold**. Tagging a ticket can auto-apply at medium confidence. Closing an account or issuing a refund should require high confidence or human approval (lesson 020).
- Human decisions are new labeled data. Feed them back into your eval set and few-shot examples.

### Step 5: Extraction specifics

Extraction (pulling fields from an invoice, contract, or email) adds its own rules:

- Make fields **nullable** or optional. If the invoice has no PO number, the right answer is `null`, not an invented one. Tell Claude explicitly: "Use null if the field is not present. Do not guess."
- Ask for a **supporting quote** for critical fields, then check in code that the quote really appears in the source. This catches hallucinations (lesson 033) and supports citations (lesson 015).
- Normalize in code, not in the prompt, where possible (dates, currency, phone formats). Ask the model for the value as written, then parse it deterministically.
- Run **cross-field checks** in code: line items should sum to the total; the end date should be after the start date. Failed checks go to retry or human review.
- Large documents: use PDF or image input (lesson 017), and for bulk jobs use the Batches API (lesson 030) at lower cost with caching of the shared instructions (lessons 003, 034).

### Step 6: Measure it correctly

Overall accuracy hides problems, especially with imbalanced classes. If 95% of tickets are `other`, a model that always says `other` scores 95%.

- Build a labeled set that **oversamples rare classes** (lesson 007).
- Report **precision and recall per class**, and look at the confusion matrix.
- Choose the metric by the cost of errors. Missing a `security_incident` (low recall) is worse than over-flagging (low precision), so tune toward recall and let humans filter.
- Track the **auto-handled rate** and **escalation rate** in production. A sudden shift means drift in inputs or a model or prompt change (lessons 027, 039).
- Sample some auto-handled items for human audit to catch silent errors.

### Putting it together

```python
def triage(ticket):
    r = classify(ticket, model=SMALL)
    if valid(r) and r["category"] != "other" and r["confidence"] == "high":
        return act(r)
    r = classify(ticket, model=LARGE)
    if valid(r) and r["confidence"] != "low":
        return act(r)
    return send_to_human(ticket, r)
```

## Common exam traps

- **Parsing free text for the label.** The better answer is a forced tool call with an `enum` schema.
- **Treating self-reported confidence as a probability.** It is uncalibrated; calibrate against labeled data.
- **No "unknown" or "other" option.** The model is then forced to pick a wrong label, and errors are silent.
- **Reporting only accuracy on imbalanced data.** Use per-class precision and recall.
- **Using the largest model for every item.** A cascade (small first, escalate on low confidence) usually meets quality at lower cost.
- **Letting the model invent missing fields.** Fields should be nullable, with an instruction not to guess and a quote check in code.
- **Same threshold for every action.** Higher-impact actions need higher confidence or a human.
- **Trusting the schema alone.** Validate output in code too.

## Practice questions

<details>
<summary>Question 1: A ticket classifier sometimes returns labels that are not in your list, and your parser crashes. What is the most robust fix?</summary>

Define a tool whose input schema has the category as an `enum`, and force it with `tool_choice` naming that tool. This guarantees a structured tool call with constrained values. Also validate in code and route invalid results to a retry or review path, and include `other` or `unknown` so the model always has a valid label.
</details>

<details>
<summary>Question 2: Your classifier is 96% accurate overall, but the security team says it misses real incidents. What should you check, and what should you change?</summary>

Overall accuracy hides poor performance on a rare class. Check per-class precision and recall for `security_incident` on a labeled set that oversamples that class. Because a missed incident is costly, tune for recall: improve the label definition and examples, lower the threshold for escalation to a human, and accept more false positives. Monitor the class's recall in production with audited samples.
</details>

<details>
<summary>Question 3: You must process 2 million invoices overnight, extracting the vendor, total, and PO number. Some invoices have no PO number. Describe a cost-aware, reliable design.</summary>

Use the Message Batches API for the bulk, non-urgent workload, with a small model first and prompt caching for the shared instructions and examples. Use a schema with nullable fields and an instruction to return null rather than guess, plus a supporting quote for each critical field that code verifies against the source text. Run cross-field checks (such as line items summing to the total). Escalate failures or low-confidence items to a larger model or a human queue, and audit a sample of auto-accepted results.
</details>

## Key takeaways

- Treat classification and extraction as pipelines: schema, validation, confidence routing, and measurement.
- Force a closed label set with an enum tool schema and `tool_choice`, and still validate in code.
- Always give the model a way to say "unknown", and make missing fields nullable.
- Self-reported confidence is a signal, not a probability; calibrate thresholds on labeled data.
- Use a cascade: cheap model first, escalate or hand to a human when unsure, with stricter thresholds for riskier actions.
- Evaluate per class with precision and recall, oversample rare classes, and keep auditing in production.
