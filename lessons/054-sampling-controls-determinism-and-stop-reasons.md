# Sampling Controls, Determinism, and Stop Reasons: temperature, max_tokens, stop_sequences

## What you will learn

- What `temperature`, `top_p`, and `top_k` change, and when to touch them at all
- Why Claude is never guaranteed to be fully deterministic, and how to build around that
- How `max_tokens` and `stop_sequences` shape output, cost, and latency
- How to handle every `stop_reason` value correctly in application and agent code
- How to detect and recover from truncated output

## Explanation

Earlier lessons used these parameters in passing (001 for the request shape, 014 for thinking, 052 for tests). This lesson explains them as a set of **output controls** and shows how the response tells you why generation ended.

### Sampling parameters

Claude generates one token at a time by sampling from a probability distribution. The parameters change how that sampling works.

| Parameter | Effect | Typical use |
|---|---|---|
| `temperature` (0.0 to 1.0) | Low = more focused and repeatable. High = more varied. | Near 0 for classification, extraction, and analysis. Higher for brainstorming and creative text. |
| `top_p` | Sample only from the smallest set of tokens whose probability adds up to p. | Advanced. Alternative way to limit randomness. |
| `top_k` | Sample only from the k most likely tokens. | Advanced. Removes "long tail" tokens. |

Rules of thumb:

- **Change one knob at a time.** Adjust `temperature` *or* `top_p`, not both. Some newer models reject or ignore certain combinations and fixed values, and extended thinking restricts them (lesson 014). Always check the current model docs, and do not hard-code assumptions across model versions (lesson 027).
- **Prompt quality matters more than sampling.** If answers are wrong, a lower temperature will not fix a vague prompt (lesson 012).
- Temperature 0 gives *more* consistent output, not *identical* output.

```python
resp = client.messages.create(
    model=MODEL,            # pinned ID, see lesson 027
    max_tokens=300,
    temperature=0.0,        # extraction task: favor repeatability
    messages=[{"role": "user", "content": "Extract the invoice number: ..."}],
)
```

### Determinism: what you can and cannot promise

Even at temperature 0, outputs can differ between calls because of floating-point and infrastructure effects. There is no seed parameter that guarantees identical output. So:

- Do **not** write tests that assert exact output strings from live calls. Use mocks and replay (lesson 052), or assert on structure and properties.
- Do **not** use "same input gives same output" as a correctness assumption, for example as a cache key for correctness. Cache *results* you have already validated instead.
- To get stable *behavior*, constrain the output: structured output with schema validation (lessons 033 and 043), forced tool use with `tool_choice`, and clear prompts with examples.
- For evals, run each case several times and report a pass rate (lesson 031).

### max_tokens: a ceiling, not a target

`max_tokens` is required. It caps the **output** tokens for that response. It does not tell Claude to write that much, and it does not make Claude write more concisely. If Claude reaches the cap it stops mid-thought.

- Set it based on the longest valid answer you expect, plus headroom.
- With extended thinking, thinking tokens count toward `max_tokens` (lesson 014).
- Rate limits and cost estimates use output tokens, so a sensible cap bounds worst-case spend (lessons 036 and 051).
- To get shorter answers, say so in the prompt ("under 80 words"). Do not rely on a low cap, because the answer will be cut off instead of shortened.

### stop_sequences: stop early on a marker

`stop_sequences` is a list of strings. When Claude is about to produce one, generation halts and the sequence is **not** included in the output.

```python
resp = client.messages.create(
    model=MODEL,
    max_tokens=500,
    stop_sequences=["</answer>"],
    messages=[{"role": "user",
               "content": "Think in <scratch> tags, then give the final result inside <answer> tags."}],
)
# resp.stop_reason == "stop_sequence"; resp.stop_sequence == "</answer>"
```

Uses: ending at a delimiter, cutting off boilerplate, and saving output tokens when you only need the first part. Remember that the closing marker is missing from the text, so re-add it if you parse XML.

### stop_reason: always read it

Every response says why it ended. Production code should branch on it.

| `stop_reason` | Meaning | What to do |
|---|---|---|
| `end_turn` | Claude finished naturally. | Use the answer. |
| `max_tokens` | Hit your `max_tokens` cap. Output is **truncated**. | Do not trust it as complete. Retry with a higher cap, continue, or fail clearly. |
| `stop_sequence` | A stop sequence matched. | Use the text; check `stop_sequence` to see which one. |
| `tool_use` | Claude wants to call a tool. | Run the tool, return a `tool_result`, call again (lessons 002 and 004). |
| `pause_turn` | A long server-tool turn was paused. | Send the response back as-is to continue (lesson 025). |
| `refusal` | Claude declined for safety reasons. | Show a graceful message; do not retry blindly (lesson 033). |

Other values may be added over time, so write a default branch that logs unknown reasons instead of crashing.

A common agent bug: the loop only checks for `tool_use` and treats everything else as "done." If a tool call is cut by `max_tokens`, its JSON input may be incomplete. Handle it like this:

```python
if resp.stop_reason == "max_tokens":
    # Never execute a tool call from a truncated response.
    # Retry with a larger max_tokens, or report the failure.
    ...
elif resp.stop_reason == "tool_use":
    ...
elif resp.stop_reason in ("end_turn", "stop_sequence"):
    ...
else:
    log.warning("unexpected stop_reason", resp.stop_reason)
```

### Recovering from truncation

1. **Prevent it**: raise `max_tokens`, or ask for shorter output.
2. **Stream it** for long outputs, so users see progress and you avoid long-request timeouts (lesson 026).
3. **Continue it**: for text, send the partial answer back as the final assistant message and ask Claude to continue. Keep the prefix exact, with no trailing whitespace. Validate that the combined output is well-formed.
4. **Split the work**: for very long documents, use chunking or map-reduce instead (lesson 044).
5. **Never** parse truncated JSON and hope. Validate and fail closed (lesson 033).

## Common exam traps

- **"Temperature 0 makes output identical every time."** No. It reduces variance but does not guarantee identical output.
- **"Set both temperature and top_p to tune precisely."** Tune one. Some models restrict combining them.
- **"A low `max_tokens` makes Claude write shorter answers."** It only truncates. Ask for brevity in the prompt.
- **"`max_tokens` is the context window."** No. The context window is total input plus output capacity. `max_tokens` caps only the output of one response.
- **Treating any non-`tool_use` response as complete.** `max_tokens` means truncated.
- **Executing a tool call from a `max_tokens` response.** The arguments may be incomplete.
- **"The stop sequence appears at the end of the text."** It is not included in the output.
- **Fixing wrong answers by lowering temperature** instead of improving the prompt or adding validation.

## Practice questions

1. A nightly job extracts fields from invoices. The team sets `temperature=0` and writes a test asserting the exact output string from a live call. The test fails occasionally. What is the best explanation and fix?
2. An agent loop ends whenever `stop_reason != "tool_use"`. Users report that long reports are sometimes cut off in the middle and presented as final. What is the bug and the fix?
3. You want Claude to reason in `<scratch>` tags but return only the text inside `<answer>` tags, and you want to stop paying for output after the answer. How can `stop_sequences` help, and what must you remember when parsing?

<details>
<summary>Answers</summary>

1. Temperature 0 reduces variance but does not guarantee identical outputs, so exact-string assertions on live calls are flaky. Fix: use a schema or structured output and assert on parsed fields, use mocks or recorded responses for deterministic unit tests (lesson 052), and measure pass rates over repeated runs for evals.
2. The loop treats `max_tokens` (truncation) as a normal finish. Fix: branch explicitly on `stop_reason`. For `max_tokens`, retry with a higher cap, continue the output, stream and chunk the work, or surface an error. Never present truncated output as complete, and have a default branch for unknown reasons.
3. Set `stop_sequences=["</answer>"]`. Generation halts as soon as Claude would emit the closing tag, which saves the tokens after it. The stop sequence is not included in the returned text, so append the closing tag yourself if your parser needs well-formed XML. Also check that `stop_reason == "stop_sequence"` and that an `<answer>` opening tag exists.

</details>

## Key takeaways

- Sampling parameters tune variety. They do not fix bad prompts. Change one at a time and check model-specific limits.
- Claude is not guaranteed deterministic, even at temperature 0. Test structure and pass rates, and use mocks for exact tests.
- `max_tokens` is a hard ceiling that truncates. It is not a length instruction.
- `stop_sequences` end generation at a marker and are excluded from the output.
- Always branch on `stop_reason`. Treat `max_tokens` as incomplete, never run truncated tool calls, and keep a default branch for new values.
