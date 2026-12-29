# The Customization Ladder: Prompting, RAG, Tools, and Fine-Tuning

## What you will learn

- The four ways to adapt Claude to your task and what each one actually changes
- How to diagnose the failure first (knowledge, behavior, action, or capability) and pick the matching lever
- Why you climb the ladder cheapest-first, and how evals tell you when to climb
- How fine-tuning differs from the other levers, and why it is rarely the first answer
- The traps: fixing knowledge gaps with fine-tuning, and fixing format problems with RAG

## Explanation

Claude is a general model. To make it work well for your product you have four levers. They change different things, so the right choice depends on **what is going wrong**.

| Lever | What it changes | Typical fix for |
|---|---|---|
| **Prompting** (system prompt, examples, structure; lessons 012, 053) | Instructions and behavior for this call | Wrong tone, wrong format, missed steps |
| **RAG** (lesson 015, 057) | The facts in context | Missing, private, or fast-changing knowledge |
| **Tools / MCP** (lessons 002, 005) | What Claude can do or look up live | Needs actions, live data, exact computation |
| **Fine-tuning** | The model's weights | Consistent style or narrow task at scale, after the others are exhausted |

### Step 1: diagnose the failure

Look at failing eval cases (lesson 007) and name the cause:

- **Knowledge gap**: "What is our refund window?" The model does not have the fact. Fix: RAG or a tool. Prompting cannot invent a fact, and fine-tuning is a poor way to store facts that change.
- **Behavior gap**: the facts are in context but the answer ignores the format, tone, or policy. Fix: better prompt, examples, structured output (lesson 033).
- **Action gap**: it must check an order, run code, or write to a system. Fix: tools.
- **Capability gap**: even with perfect context and instructions, the model reasons wrongly. Fix: a stronger model, extended thinking (lesson 014), or routing hard cases (lesson 058). Only then consider fine-tuning.

### Step 2: climb cheapest-first

Order by cost and reversibility:

1. **Prompt** changes ship in minutes and roll back instantly (lesson 039).
2. **Add retrieval or tools** when the diagnosis says knowledge or action.
3. **Use a bigger model or more reasoning** when capability is the limit.
4. **Fine-tune** last. It needs labelled data, training time, ongoing re-training when the base model or your policy changes, and it ties you to one model version (lesson 027).

Each step needs an eval showing the previous step plateaued. "We tried it and it felt better" is not evidence.

```python
# Same question, three different fixes
# Knowledge gap  -> retrieve the policy and put it in context
docs = search("refund window policy")
prompt = f"<policy>{docs}</policy>\nAnswer using only the policy.\n{question}"

# Behavior gap   -> show the format you want
system = "Reply as JSON: {\"answer\": str, \"cited_section\": str}. Example: ..."

# Action gap     -> expose a tool
tools = [{"name": "get_order_status", "description": "...", "input_schema": {...}}]
```

### Where fine-tuning fits

Fine-tuning trains on example input/output pairs so the model internalizes a pattern. It can help when:

- You need a **very consistent style or format** that long prompts keep missing.
- A **narrow, high-volume task** lets a smaller fine-tuned model replace a bigger prompted one, cutting cost and latency.
- Prompts have become huge just to carry examples (though prompt caching, lesson 034, often removes this cost more simply).

It does **not** reliably add new factual knowledge, it does not stay current, and it can regress on things outside the training data. Availability of fine-tuning for Claude models is limited and platform-specific (for example through certain cloud providers), so check current documentation rather than assuming it. Many exam scenarios have a correct answer that avoids fine-tuning entirely.

### Combine, do not choose one

Real systems stack levers: a good system prompt, retrieval for facts, tools for actions, and a router for cost. Add them in response to measured failures, one at a time, so you can tell which change helped.

## Common exam traps

- **"Fine-tune it on our documents so it knows our policies."** Wrong lever. Policies change and facts belong in retrieval, with citations.
- **"Use RAG to make the output follow our JSON format."** Retrieval supplies facts, not format. Use prompting, examples, or structured output.
- **Skipping the diagnosis.** Choosing a lever before reading failing cases is the root mistake.
- **Treating fine-tuning as a one-time cost.** Retraining, data curation, and model-version migration recur.
- **Changing several levers at once.** You cannot attribute the improvement or the regression.

## Practice questions

<details>
<summary>Show questions and answers</summary>

**1. A support bot gives accurate answers in the wrong tone and ignores your required three-part answer layout. Policy text is already in the context. What first?**
Improve the prompt: state the layout, add one or two examples, and consider structured output. This is a behavior gap, so RAG and fine-tuning are unnecessary.

**2. Your product catalog changes daily and the model quotes outdated prices. A teammate proposes fine-tuning monthly. What is better?**
Give Claude a tool or retrieval step that reads current prices at request time. Fine-tuning stores stale facts and cannot keep up with daily changes.

**3. After good prompts, retrieval, and a stronger model, a high-volume classification task still costs too much and a smaller model misses your label style. What might you consider, and what must you have first?**
Fine-tuning a smaller model, where available. You need a labelled dataset, an eval set showing the prompted approaches plateaued, and a plan to retrain when the base model or labels change.

</details>

## Key takeaways

- Diagnose first: knowledge, behavior, action, or capability gap.
- Match the lever: RAG for facts, prompts for behavior, tools for actions, stronger models for reasoning.
- Climb cheapest and most reversible first, justified by evals.
- Fine-tuning is a late, narrow option for style or cost at scale, not a way to add changing knowledge.
- Change one lever at a time and measure.
