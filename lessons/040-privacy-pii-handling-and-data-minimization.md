# Privacy and PII Handling: Data Minimization, Redaction, Retention, and Audit Trails

## What you will learn

- How to map where personal data (PII) flows in a Claude application: prompts, tool results, logs, caches, memory, and eval sets.
- How to apply data minimization, redaction, and reversible tokenization before data reaches the model.
- How to keep PII out of the places teams forget: logs, traces, `metadata`, memory stores, and test datasets.
- How retention, deletion requests, and audit logging fit into an architecture (building on lessons 021, 024, and 037).
- Which exam traps appear in privacy and compliance scenarios.

## Explanation

Every piece of text you send to Claude is a data transfer. Privacy design starts by asking: **what personal data does the model really need to do this task?** Everything else should be removed, masked, or never fetched.

### 1. Map the data flow

PII can enter and persist in many places, not only the user message:

| Location | Example leak |
|---|---|
| Prompt and conversation history | User pastes a credit card number |
| Tool results | `get_customer` returns the full record, including address and date of birth |
| RAG chunks | A support ticket indexed with names and emails (lesson 015) |
| Logs and traces | Full prompts logged for debugging (lesson 021) |
| Agent memory and scratchpads | Memory file stores a user's health detail (lesson 022) |
| Eval datasets | Production transcripts copied into a golden set (lesson 039) |
| API `metadata` | `user_id` set to an email address |

Draw this map first. You cannot protect a flow you have not found.

### 2. Minimize at the source

The best protection is not sending the data. Apply minimization in your **tools**, because you control what they return (lesson 019):

```python
def get_customer(customer_id: str) -> dict:
    row = db.fetch(customer_id)
    # Return only what the task needs, not the whole row.
    return {
        "plan": row["plan"],
        "status": row["status"],
        "last_invoice_paid": row["last_invoice_paid"],
    }
```

Rules of thumb:

- Return fields, not records. Prefer "is the account verified: yes/no" over the ID document number.
- Scope retrieval per user or tenant so one person's data cannot enter another's context (lesson 037).
- Do this in code. A system prompt saying "never reveal the address" does not remove the address from the context window.

### 3. Redact or tokenize before the model

When PII appears in free text (emails, tickets, call transcripts), detect and replace it **before** the API call. Two common approaches:

| Approach | How it works | Use when |
|---|---|---|
| Redaction | `john@x.com` becomes `[EMAIL]` permanently | The task does not need the value (summarization, classification) |
| Reversible tokenization | `john@x.com` becomes `<EMAIL_1>`; a vault maps it back | The final output must contain the real value (drafting a reply) |

```python
def tokenize(text, vault):
    for kind, value in detect_pii(text):          # regex + NER, your detector
        token = vault.add(kind, value)            # e.g. "<EMAIL_1>"
        text = text.replace(value, token)
    return text

safe = tokenize(ticket_text, vault)
resp = client.messages.create(model=MODEL, max_tokens=500,
    system="Draft a reply. Keep placeholders like <EMAIL_1> unchanged.",
    messages=[{"role": "user", "content": safe}])
final = vault.restore(resp.content[0].text)       # re-insert real values locally
```

Keep the vault inside your trust boundary. Detectors are imperfect (misses and false positives), so treat them as one layer, not a guarantee, and test them with an eval set of tricky cases.

Also remember **output**: Claude can repeat PII that was in its context. Add an output check before text is shown to a different audience, logged, or sent to another system (lessons 008 and 033).

### 4. Keep PII out of logs, traces, and metadata

Observability is the most common accidental leak.

- Log IDs, token counts, release IDs, and request IDs, not full prompts, by default.
- If you must store prompts for debugging, use a separate, access-controlled store with a short retention period, and redact first.
- Use an opaque identifier (a hash or internal ID) in the request `metadata` field, never an email or name.
- Do not copy production transcripts into eval sets or few-shot examples without anonymizing them.
- Prompt caching stores processed prompt content for a short time on the provider side. It does not change your obligations: do not put data in a cached prefix that you would not send at all, and keep per-user data out of shared prefixes (lessons 034 and 037).

### 5. Retention, deletion, and consent

- **Retention**: decide how long conversation history, memory files, and logs live, and enforce it with automatic expiry rather than manual cleanup.
- **Deletion requests**: if a user asks to be forgotten, you must be able to find and delete their data in your own stores: conversation DB, vector index, memory files, logs, and eval sets. Tag everything with a subject ID so this is a query, not an archaeology project.
- **Provider-side terms**: what the provider retains and whether it trains on your data is governed by the commercial terms and the platform you use (direct API, Bedrock, Vertex AI; lesson 024). Check the current policy and any zero-data-retention option for your account rather than assuming.
- **Consent and purpose**: only use data for the purpose users agreed to. Using support transcripts to fine-tune or evaluate may need separate consent.

### 6. Audit trails

Regulated settings need to answer "who accessed what, when, and why". Log **access events**, not content:

```json
{"ts": "2026-12-10T09:14:02Z", "actor": "agent:support-v12", "on_behalf_of": "user_8f3a",
 "action": "get_customer", "fields": ["plan", "status"], "release": "support_agent@2026-12-09.2"}
```

Pair this with human approval for high-risk reads and writes (lesson 020) and least-privilege credentials (lesson 035).

### 7. Putting it together

```
user input -> PII detector -> tokenized text -> Claude
                                  |               |
                  minimal tool results <- tools (field-level, tenant-scoped)
                                                  |
output check -> restore tokens locally -> user    logs: IDs + counts only
```

## Common exam traps

1. **"Add 'do not reveal personal data' to the system prompt."** This is not a privacy control. If the data is in the context, it can leak. Remove it upstream.
2. **Returning the full database row from a tool** "for convenience". Minimize at the tool.
3. **Using an email address as the `metadata` user ID.** Use an opaque ID.
4. **Logging full prompts and responses by default.** Logs become a second, less protected copy of your PII.
5. **Treating regex redaction as complete.** Detectors miss cases; combine minimization, detection, output checks, and testing.
6. **Redacting when the task needs the value.** A reply draft needs the real name; use reversible tokenization with a local vault.
7. **Forgetting derived stores.** Vector indexes, memory files, caches, and eval sets also hold PII and must be covered by retention and deletion.
8. **Assuming the model "forgets" between calls.** The API is stateless, but your history, memory, and logs are not.

## Practice questions

<details>
<summary>Question 1: A support agent's <code>get_customer</code> tool returns the full customer row, and the system prompt tells Claude not to mention home addresses. A security review flags this. What is the best fix?</summary>

**Answer:** Change the tool to return only the fields the task needs (for example plan, status, and payment state) and omit the address entirely. Prompt instructions are a soft control, and the address would still sit in the context window, where it can be leaked through errors, injection, or logs. Minimizing in the tool removes the risk in code. The prompt rule can stay as defense in depth.
</details>

<details>
<summary>Question 2: You summarize support tickets that contain names and emails, and the summaries never need those values. Separately, you draft customer replies that must address the customer by name. Which technique fits each?</summary>

**Answer:** Summaries: permanent redaction (`[NAME]`, `[EMAIL]`), because the values are not needed. Reply drafts: reversible tokenization, sending placeholders such as `<NAME_1>` to Claude and restoring the real values locally from a vault after the response. In both cases, test the detector and check outputs, since detection is imperfect.
</details>

<details>
<summary>Question 3: A user requests deletion of their data. Your app stores chat history in a database, embeddings in a vector index, notes in an agent memory directory, and full prompts in debug logs. What architectural choice makes this manageable?</summary>

**Answer:** Tag every record in every store with a subject or tenant ID at write time, set retention limits with automatic expiry, and keep debug logs minimal and redacted. Deletion then becomes a query across known stores. Without the data-flow map and consistent IDs, derived copies (index, memory, logs, eval sets) get missed.
</details>

## Key takeaways

- Start with a data-flow map: prompts, tool results, RAG, logs, memory, caches, and eval sets can all hold PII.
- Minimize in code (field-level, tenant-scoped tools). Prompt instructions are not a privacy control.
- Redact when the value is unneeded; tokenize reversibly when the output must contain it, with the vault inside your trust boundary.
- Keep logs, traces, and `metadata` free of raw PII; log IDs, counts, and release versions.
- Plan retention, deletion, and audit logging up front, and verify provider-side data terms for your platform instead of assuming.
