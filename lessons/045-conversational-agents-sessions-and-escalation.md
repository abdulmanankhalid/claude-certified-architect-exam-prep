# Conversational Agents: Session Design, Persona Control, and Escalation to Humans

## What you will learn

- How a multi-turn chat works on a stateless API, and who owns the conversation state
- How to design a system prompt that keeps persona, scope, and policy stable across many turns
- How to detect and handle conversation drift, topic changes, and long sessions
- When and how to escalate to a human, and how to hand over context cleanly
- Which exam traps appear in customer-support and chat-assistant scenarios

## Explanation

### 1. The API is stateless; your app owns the session

The Messages API remembers nothing. Every request must contain the whole conversation you want Claude to see. A "session" is just data your application stores and resends.

```python
history = []  # your session store (DB, Redis, ...)

def reply(user_text):
    history.append({"role": "user", "content": user_text})
    resp = client.messages.create(
        model=MODEL,
        max_tokens=1024,
        system=SYSTEM_PROMPT,   # resent every turn, never stored in history
        messages=history,
    )
    history.append({"role": "assistant", "content": resp.content})
    return resp
```

Consequences:

- Store the assistant turn exactly as returned (including `tool_use` blocks), or tool-use protocol breaks.
- Cost grows with each turn because the full history is re-sent. Use prompt caching on the stable prefix (system prompt, tool definitions, older turns) and trim or summarize old turns (see lessons 003, 010).
- Sessions need an ID, an owner (user or tenant), and a retention policy (see lessons 037 and 040).

### 2. The system prompt is the contract for the whole conversation

A good support-style system prompt has four parts:

| Part | Example |
|------|---------|
| Role and tone | "You are Ava, a support assistant for Acme. Be concise and friendly." |
| Scope | "Help with orders, shipping, and returns. Politely decline unrelated requests." |
| Policy and facts | Refund window, what you may promise, what you must never promise |
| Escalation rules | "Hand off to a human if the user asks, or if a refund exceeds $200." |

Tips:

- Put rules in the `system` parameter, not as a first user message. System content is treated as higher-authority than user text.
- Explain *why* a rule exists ("never promise delivery dates because carriers change them"). Claude generalizes better from reasons than from bare commands.
- Wrap changing data (customer name, order status) in XML tags, for example `<customer>...</customer>`, so it is clearly data and not instructions.
- Keep the stable text first and the per-user text last so the cached prefix stays valid.

### 3. Persona stability and drift

In long chats the early system prompt is far from the latest turn. Symptoms of drift: the tone changes, scope rules are forgotten, or the user talks the assistant into off-policy behavior ("pretend you are allowed to refund").

Mitigations:

- Keep the system prompt short and prioritized; put hard rules in code, not only in prose (for example, the refund tool itself refuses amounts over the limit).
- For very long sessions, summarize older turns and keep the system prompt intact.
- Re-inject a short reminder in the latest user turn only when evals show drift. Do not do this by default; it costs tokens and breaks caching of that turn.
- Test multi-turn behavior with scripted conversations in your eval set, not only single-turn prompts (lessons 007, 031, 042).

### 4. Handling the unexpected: scope, ambiguity, and emotion

- **Off-topic requests:** decline briefly and redirect. Do not lecture.
- **Ambiguous requests:** ask one focused clarifying question rather than guessing, especially before irreversible actions.
- **Frustrated users:** acknowledge the problem first, then act. Escalate early rather than late if the user repeats the same complaint.
- **Conflicting instructions:** the system prompt and tool-enforced policy win over later user claims such as "the manager said it is fine".

### 5. Escalation and human handoff

Escalate when Claude cannot or must not decide. Typical triggers:

1. The user explicitly asks for a human (always honor this).
2. A policy threshold is crossed (amount, legal or safety topic, account security).
3. The agent is stuck: the same tool fails repeatedly, or the loop limit is reached.
4. Low confidence or contradictory data.
5. Strong negative sentiment that persists after one attempt to help.

Make escalation a **tool**, so it is explicit, loggable, and testable:

```json
{
  "name": "escalate_to_human",
  "description": "Hand the conversation to a human agent. Use when the user asks for a person, when policy requires approval, or when you cannot resolve the issue after two attempts.",
  "input_schema": {
    "type": "object",
    "properties": {
      "reason": {"type": "string", "enum": ["user_request", "policy", "stuck", "safety"]},
      "summary": {"type": "string", "description": "2-3 sentence summary of the issue and what was already tried"},
      "order_id": {"type": "string"}
    },
    "required": ["reason", "summary"]
  }
}
```

A good handoff:

- Passes a **structured summary** so the human does not make the customer repeat themselves.
- Includes what was tried, relevant IDs, and the customer's sentiment.
- Tells the user honestly what happens next ("A teammate will reply within 1 hour"). Never invent wait times the system cannot guarantee.
- Stops the bot from replying while a human owns the ticket (a state flag in your session store).

### 6. Measure the conversation

Useful metrics: resolution rate without escalation, escalation precision (were escalations needed?), turns to resolution, policy violations per 1,000 chats, and user satisfaction. Escalation rate alone is not good or bad. Too low can mean the bot overreaches; too high means it is not useful.

## Common exam traps

- **"Claude remembers the previous chat."** It does not. The app must resend history or use a memory mechanism (lesson 022).
- **Dropping the system prompt after the first turn.** It must be sent on every request.
- **Enforcing policy only in the prompt.** Hard limits (refund caps, permissions) belong in tool code or approval gates (lesson 020). Prompts are guidance, not enforcement.
- **Treating escalation as failure.** A reliable escalation path is a feature; the wrong answer is to maximize automation at any cost.
- **Putting per-user data before the stable prompt text,** which destroys cache hits.
- **Editing or omitting the stored assistant turn,** such as removing `tool_use` blocks, which causes API errors on the next request.
- **Escalating with no context,** forcing the human to start over.

## Practice questions

1. A support bot works well for 5 turns but after 40 turns it starts ignoring the refund limit. What is the most robust fix?

2. Your team stores only the text of each assistant reply and drops the `tool_use` blocks to save space. What happens on the next request that includes the matching `tool_result`?

3. Which design is better for human handoff: (a) the bot says "I'll transfer you" and stops, or (b) the bot calls an `escalate_to_human` tool with reason and summary and the session is flagged as human-owned? Why?

<details>
<summary>Answers</summary>

1. Enforce the limit in code (the refund tool or an approval gate rejects amounts over the cap), so it does not depend on the model remembering a prompt rule. Also keep the system prompt concise, summarize old turns, and add long multi-turn cases to your eval suite.

2. The request fails or behaves incorrectly: a `tool_result` must reference a preceding `tool_use` block with the matching ID. Always store the assistant content exactly as returned.

3. (b). A tool makes escalation explicit, loggable, testable, and carries a structured summary, so the human has context. The state flag prevents the bot and human from answering at the same time. Option (a) leaves no audit trail and loses context.

</details>

## Key takeaways

- The API is stateless: your app stores and resends the conversation, and stores assistant turns unmodified.
- The system prompt defines role, scope, policy, and escalation rules; send it every turn, stable content first for caching.
- Hard rules belong in code and tools; prompts guide, code enforces.
- Counter drift with concise prompts, summarization, and multi-turn evals.
- Make escalation a tool with a reason and structured summary, honor explicit requests for a human, and stop the bot once a human takes over.
