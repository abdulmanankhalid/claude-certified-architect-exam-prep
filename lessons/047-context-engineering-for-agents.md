# Context Engineering for Agents: Just-in-Time Retrieval, Tool-Result Clearing, and Progressive Disclosure

## What you will learn

- Why agent context is a curated, scarce resource and not a dumping ground ("context rot")
- How just-in-time retrieval and progressive disclosure keep the window small
- How to clear stale tool results and keep tool output compact
- How to load tools on demand when you have many of them
- Which exam traps appear in "the agent gets worse as the task gets longer" scenarios

## Explanation

### 1. Context engineering vs. prompt engineering

Prompt engineering (lesson 012) is about wording one prompt. **Context engineering** is deciding, on every turn of an agent loop, *what tokens are in the window at all*: system prompt, tool definitions, message history, tool results, retrieved files, and memory.

Lesson 010 covered budgeting and compaction of conversations. This lesson covers the agent-specific side: tool results and tool definitions usually dominate the window, and quality drops when the window fills with irrelevant tokens, even before the hard limit is hit. Treat context as a budget of attention: the goal is the *smallest set of high-signal tokens* that lets the next step succeed.

### 2. Pre-loading vs. just-in-time retrieval

| Approach | How it works | Good for | Risk |
|----------|--------------|----------|------|
| Pre-load everything | Stuff all docs or files into the prompt up front | Small, stable, always-needed data (and cacheable, lesson 034) | Bloat, stale data, distraction |
| Classic RAG (lesson 015) | Retrieve top-k chunks before the call | Q&A over a known corpus | Retrieval fixed before the agent knows what it needs |
| Just-in-time | Agent holds lightweight references (file paths, IDs, URLs) and loads details with tools when needed | Exploratory work: coding, research, investigation | More tool calls and latency; needs good tool design |

Most real agents use a **hybrid**: a small amount of always-needed context up front (project rules, such as CLAUDE.md in lesson 006), plus tools to fetch the rest.

```text
Weak:  system prompt contains all 400 policy documents (200k tokens)
Better: system prompt contains an index (title + one-line summary + doc ID);
        tool get_policy(doc_id) returns one document when needed
```

### 3. Progressive disclosure

Reveal information in layers, only as deep as the task requires:

1. **Index level**: names and short descriptions (cheap, always present).
2. **Detail level**: the full document, loaded when the agent picks it.
3. **Reference level**: attachments or scripts, loaded only if the detail asks for them.

Agent Skills (lesson 013) are the standard example: only each skill's name and description sit in context; the full instructions load when the skill is triggered. The same idea works for your own tools: a `search_docs` tool returns titles and snippets, and a separate `read_doc` returns the body.

### 4. Keep tool results compact

Tool results are re-sent on every later turn, so one oversized result is paid for repeatedly (and it ages badly). Design tools (lesson 019) to:

- Support **filters, pagination, and field selection** instead of returning whole tables.
- Return **identifiers plus summaries**, with a follow-up call for details.
- Enforce a **hard size cap** and say so: `"truncated: showing 20 of 3,412 rows; refine your filter"`.
- Prefer a human-readable, token-efficient format over verbose raw JSON when the model only needs a few fields.

```python
def run_query(sql: str, limit: int = 20):
    rows = db.execute(sql).fetchmany(limit + 1)
    truncated = len(rows) > limit
    return {
        "rows": rows[:limit],
        "note": f"Showing first {limit} rows. Add a WHERE clause or LIMIT to narrow."
                if truncated else "All rows shown.",
    }
```

### 5. Clear stale tool results

Once the agent has used a tool result, the raw output is often no longer needed. Options, from lightest to heaviest:

- **Tool-result clearing (context editing)**: replace old tool results with a short placeholder while keeping the tool call itself, so the agent still sees *what it did*. Anthropic's API offers this as a context-editing feature (beta features change, so check current docs). You can also do it yourself when you build the message list.
- **Write to memory first**: before clearing, have the agent save durable findings to a notes file or memory tool (lesson 022).
- **Compaction (lesson 010)**: summarize the whole history when it is near the limit.
- **Subagents (lesson 009)**: delegate a noisy search to a subagent with a fresh window; only its short conclusion returns to the parent.

Caveat: editing earlier messages **invalidates the prompt cache** from the edit point onward (lesson 034). Clear in occasional batches, not on every turn, and keep the stable prefix (system prompt, tools) untouched.

### 6. Many tools: load them on demand

Tool definitions consume tokens on every request, and a very large tool list also makes the model pick the wrong tool (lesson 019). With dozens or hundreds of tools (common with several MCP servers, lesson 005), prefer:

- **Tool search / deferred loading**: only tool names are visible at first; the agent searches and pulls in full schemas for the few it needs.
- **Routing**: a cheap first step picks a category, then only that category's tools are provided.
- **Specialized subagents** each with a small, relevant tool set.

### 7. A quick diagnosis checklist

When an agent degrades on long tasks, ask in order:

1. What is the biggest block of tokens? (Measure with token counting, lesson 010.)
2. Is it stale tool output? Cap it, clear it, or move it to a subagent.
3. Are there too many tool definitions? Defer or route them.
4. Is important state only in old messages? Persist it in memory or a notes file.
5. Is a bigger window being used to hide the problem? It only delays it.

## Common exam traps

- **"Use the largest context window and load everything."** More tokens do not mean better answers; irrelevant context hurts accuracy, cost, and latency.
- **Clearing the tool call along with the result.** The agent then forgets what it already tried and may repeat it. Clear the bulky output, keep the record.
- **Clearing or editing history every turn while using prompt caching.** This keeps invalidating the cache. Batch the edits.
- **Summarizing away facts you cannot recover.** Persist critical state (IDs, decisions, constraints) before discarding raw content.
- **Fixing tool overload by writing a longer system prompt.** The fix is fewer or deferred tools, not more instructions.
- **Assuming just-in-time retrieval is always better.** For small, stable, always-needed data, pre-loading plus caching is simpler and faster.

## Practice questions

1. A research agent runs 40 web searches, each returning about 8k tokens of raw pages. By step 25 it is slow, expensive, and starts repeating searches. What is the best set of changes?

2. An agent connects to five MCP servers exposing 150 tools in total. Tool selection errors are frequent and every request carries a large token overhead. What should the architect do?

3. A team clears old tool results on every turn to save tokens, but their cache hit rate collapsed and costs rose. Why, and what should they change?

<details>
<summary>Answers</summary>

1. Make tools return compact output (extract relevant passages, cap size), clear stale tool results while keeping the calls (so the agent knows which searches it ran), save key findings to a notes file or memory before clearing, and optionally delegate the searching to subagents that return only short conclusions. A bigger window alone would not fix repeated searches or cost.

2. Use tool search or deferred loading so only the needed tool schemas enter context, or route to category-specific toolsets or subagents with small tool lists. Trim and improve descriptions of the remaining tools. Do not just add more prompt instructions.

3. Editing earlier messages changes the prefix, so the cache is invalidated from the edit point on and each turn rewrites the cache. They should clear in occasional batches (for example when a token threshold is crossed), keep the system prompt and tool definitions stable, and place breakpoints so the stable prefix stays cached.

</details>

## Key takeaways

- Context engineering means curating what is in the window each turn; more tokens is not better quality.
- Keep lightweight references in context and fetch details just-in-time; use progressive disclosure (index, detail, reference).
- Tool results are the usual bloat: cap, filter, paginate, and clear them once used, keeping the record of the call.
- Persist important state to memory before clearing or compacting, and use subagents to absorb noisy work.
- Defer or route tools when there are many; clearing history has a prompt-cache cost, so do it in batches.
