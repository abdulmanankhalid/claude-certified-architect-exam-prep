# Multilingual Applications: Language Handling, Token Cost, Evaluation, and Localization

## What you will learn

- How Claude behaves across languages and why quality is uneven between them
- How language affects token count, cost, latency, and context budget
- How to control the response language and keep structured output stable
- How to evaluate and monitor each language separately
- Which parts of a multilingual app to localize and which to keep in one language

## Claude works in many languages, but not equally well

Claude can read, write, and translate in dozens of languages. Quality is usually strongest in high-resource languages (such as English, Spanish, French, German, Chinese, and Japanese). It can be weaker for low-resource languages, regional dialects, mixed-language text ("code-switching"), and specialized domain terms. **Never assume a score measured in one language holds in another.**

## Token cost and context budget vary by language

Tokenizers split text into tokens. The same sentence can use noticeably more tokens in some languages and scripts than in English. This affects:

- **Cost**: more tokens in and out means a higher bill per request.
- **Latency**: more output tokens take longer to generate.
- **Context window**: long documents in token-heavy languages fill the window sooner.
- **`max_tokens`**: a limit that is fine for English can truncate a Thai or Hindi answer (watch for `stop_reason: "max_tokens"`, lesson 054).

Do not estimate with a word count or an English ratio. Measure with the token counting endpoint on real samples from each language (lesson 051).

```python
for lang, sample in samples.items():
    n = client.messages.count_tokens(
        model=MODEL, messages=[{"role": "user", "content": sample}]
    ).input_tokens
    print(lang, n)   # use these numbers for budgets and max_tokens per language
```

## Controlling the response language

By default Claude usually answers in the language of the user's message. Do not leave this to chance in production. State the rule in the system prompt:

```text
Always reply in the language of the user's latest message.
If the user's language is unclear, reply in English and offer to switch.
Keep product names, code, and URLs unchanged.
```

Or force a fixed language when the app needs it (for example `Reply only in German`, using a locale from your user profile, not a guess).

Common issues to design for:

- **Instruction language mismatch**: a long English system prompt with a user writing in Japanese can make Claude drift back to English. An explicit language rule fixes most of this.
- **Mixed-language retrieval**: RAG (lesson 015) may retrieve English documents for a French question. Decide whether to answer in the user's language from English sources, and say so in the prompt. Cite the original source.
- **Translation vs. answering**: if the task is "answer", say so. If it is "translate", say so. Do not blur them.

## Structured output stays language-neutral

Keep machine-readable parts stable and put human-readable text in clearly named fields.

```json
{
  "category": "billing_issue",
  "priority": "high",
  "customer_reply": "Votre remboursement a été émis."
}
```

- Enum values, field names, and tool names stay in **one language** (usually English). Code that branches on `"billing_issue"` must not break because the user wrote in Korean.
- Only free-text fields (`customer_reply`) are in the user's language.
- Validate with a schema (lesson 033), and never parse the localized text to make decisions.

## Prompting patterns

- **One prompt, language variable**: a single English prompt with `{target_language}` is easier to maintain and version (lesson 039) than N translated prompts.
- **Examples in the target language**: few-shot examples (lesson 012) in the user's language often help for tone and format, especially for low-resource languages.
- **Localize tone, not just words**: formality (tu/vous, keigo), date, number, and currency formats differ by locale. Pass the locale and give explicit rules.
- **Do not translate-then-answer by default**: a pivot through English adds cost and latency, and may lose nuance. Test it against answering directly, and use it only if evals show it helps.

## Evaluation and monitoring per language

An average score hides weak languages. Build the eval set (lesson 007) with a slice per supported language.

1. **Native-quality test cases**: written or reviewed by native speakers, not only machine-translated from English.
2. **Per-language metrics**: accuracy, refusal rate, format-valid rate, truncation rate, and tokens per request.
3. **Judge caution**: an LLM judge (lesson 041) may be less reliable in some languages. Calibrate it against human labels in each language you ship.
4. **Safety tests in every language**: red team (lesson 042) in each supported language, since attacks and policy edge cases can be phrased in ways that an English-only test never covers.
5. **Production monitoring**: tag traces with detected language (lesson 021) so a regression in one language is visible.

## What to localize

| Layer | Localize? |
|---|---|
| User-facing replies | Yes, match the user's language |
| System prompt | Usually one language plus a language rule |
| Tool names, schemas, enums | No, keep stable |
| Error messages shown to users | Yes, via your app, not raw model text |
| Logs and traces | Keep one language plus a `language` field |
| Safety and privacy rules (lesson 040) | Apply the same policy in every language |

## Common exam traps

- **"Claude is multilingual, so one English eval is enough."** Wrong. Evaluate each supported language separately.
- **Estimating tokens or cost from English word counts.** Token counts differ by language. Measure them.
- **Localizing enum values or tool names.** This breaks downstream code. Localize only free-text fields.
- **Assuming the response language will follow automatically.** State a language rule in the prompt.
- **Translating every prompt into every language by default.** One maintained prompt with a language variable is usually better. Test before adding translated prompt copies.
- **Applying guardrails only to English input.** Safety checks must work in every supported language.

## Practice questions

<details>
<summary>Question 1: Your app works well in English. After launching in Thai, you see many answers cut off mid-sentence, and costs per request are higher than forecast. What is the most likely cause and the fix?</summary>

**Answer:** Thai text typically uses more tokens than the equivalent English, so the `max_tokens` limit tuned for English truncates answers (`stop_reason: "max_tokens"`) and cost forecasts based on English were too low. Measure real Thai samples with token counting, raise `max_tokens` for that locale, and update the budget and the context-window planning.
</details>

<details>
<summary>Question 2: A support classifier returns JSON. A developer translates the enum values (such as "billing_issue") into each user's language so the output "feels native". What is wrong with this design?</summary>

**Answer:** Downstream code branches on stable enum values. Localized values break routing, schema validation, and analytics. Keep enums, field names, and tool names in one language, and put localized text only in free-text fields such as `customer_reply`.
</details>

<details>
<summary>Question 3: Overall accuracy on your eval is 94% after adding Portuguese, Hindi, and Swahili. Is it safe to ship all three?</summary>

**Answer:** Not yet. The average can hide a weak language. Slice the eval by language, using native-reviewed test cases, and check accuracy, refusal, format-valid, and truncation rates for each. Calibrate any LLM judge against human labels per language, and run safety tests in every language. Ship only the languages that meet the bar, and monitor each in production.
</details>

## Key takeaways

- Language quality is uneven, so evaluate and monitor each language separately.
- Tokens per sentence vary by language. Measure them for cost, latency, context, and `max_tokens`.
- State the response-language rule in the system prompt, and use the user's locale.
- Keep machine-readable fields (enums, keys, tool names) in one language, and localize only free text.
- Prefer one maintained prompt with a language variable. Add translated prompts only when evals justify it.
- Apply safety, privacy, and guardrails equally in every supported language.
