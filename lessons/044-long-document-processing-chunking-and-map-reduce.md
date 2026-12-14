# Long-Document Processing: Chunking, Map-Reduce, and Hierarchical Summarization

## What you will learn

- When a document should go in one prompt and when it must be split
- How to chunk with sensible boundaries and overlap
- How the map-reduce and refine patterns work, and their trade-offs
- How to keep facts traceable (page and section references) through every stage
- How to control cost and failures across many chunk calls

## Explanation

### Step 0: Do you need to split at all?

Claude has a large context window (lesson 010), so first count tokens (`count_tokens`). If the whole document fits with room for instructions and output, **one call is usually best**: Claude sees all cross-references at once. Prompt caching (003, 034) makes asking many questions about the same document cheap. Very long inputs still cost more, can dilute attention ("lost in the middle"), and may exceed the window. Split only when the document does not fit, or when the task is naturally per-section.

Rule of thumb: put the document first, the question last, and wrap it in tags (012):

```
<document id="contract-7">...</document>
<question>List all termination clauses.</question>
```

### Step 1: Chunk sensibly

- Split on **structure** (headings, paragraphs, pages, clauses), not at a fixed character count that cuts sentences in half.
- Keep chunks well under the window, for example 5k to 20k tokens, so the model can attend to them well.
- Add a small **overlap** (or repeat the section heading) so a fact spanning a boundary is not lost.
- Attach **metadata** to each chunk: document id, section title, page range.

```python
def chunk(sections, max_tokens=8000):
    batch, size = [], 0
    for s in sections:                      # sections already split on headings
        t = count_tokens(s.text)
        if batch and size + t > max_tokens:
            yield batch; batch, size = [], 0
        batch.append(s); size += t
    if batch: yield batch
```

### Pattern A: Map-reduce

1. **Map**: run the same prompt on each chunk independently, each producing a small structured result.
2. **Reduce**: combine the partial results in a final call.

```python
partials = parallel_map(lambda c: ask(MAP_PROMPT, c), chunks)   # independent, parallel
final = ask(REDUCE_PROMPT, json.dumps(partials))
```

Strengths: map calls are independent, so they run in parallel (faster), can use a cheap model (011), can go through the Batches API (030), and a failed chunk can be retried alone.
Weakness: no chunk sees the others, so cross-chunk reasoning (a definition in section 2 used in section 9) can be lost.

If the partial results themselves are too large, reduce **hierarchically**: reduce groups of partials into mid-level summaries, then reduce those (a tree).

### Pattern B: Refine (sequential)

Carry a running summary: `summary = ask(prompt, summary, chunk_i)` for each chunk in order. It preserves narrative flow and cross-chunk context, but it is **sequential** (slow), errors can compound, and early details get squeezed out as the summary grows.

### Choosing

| Need | Pattern |
|---|---|
| Fits in context | Single call (+ caching) |
| Independent per-section facts (extraction, classification) | Map-reduce |
| Narrative, story, or evolving state | Refine |
| Specific question over a huge corpus | Retrieval (RAG, 015), not summarization |

### Keep facts traceable

Ask every map step to return **quotes or locators** with each finding, and pass them through the reduce step. Then the final answer can cite sources (015) and you can verify claims against the text (033). A summary of summaries with no locators is a hallucination risk: each stage can drop or distort detail.

Prefer **extracting** in the map step (structured fields, verbatim quotes) over free-form summarizing. Extraction loses less information and merges cleanly.

### Operational concerns

- **Cost**: total input tokens are about the document size once (plus overlap), plus the reduce step. Use a small model for map and a stronger one for reduce only if needed.
- **Rate limits and retries** (016): bound concurrency; retry failed chunks individually; make steps idempotent (038).
- **Partial failure**: never silently drop a failed chunk. Report which sections were not processed.
- **Evaluation** (007): compare against a human-written reference on a sample, and test needles placed in the middle and at chunk boundaries.
- **Untrusted text** (008): each chunk may contain injected instructions; map outputs fed into the reduce step are also untrusted data.

## Common exam traps

- Splitting a document that fits comfortably in the context window. A single call is simpler and sees everything.
- Using refine when the task is parallelizable; it is needlessly slow.
- Using map-reduce for a question that needs cross-chunk reasoning, with no overlap or global pass.
- Fixed-size character splits that cut through sentences or tables.
- Summarizing in the map step and losing locators, so the final answer cannot cite or be verified.
- Silently skipping chunks that errored.
- Using summarization to answer a narrow question over a huge corpus, where retrieval is the right tool.

## Practice questions

1. A 60-page report fits easily in the context window and you must answer 20 different questions about it. What do you do?
2. You must extract every date and dollar amount from 2,000 independent invoices-worth of pages in one huge file. Which pattern, and how do you speed it up and cut cost?
3. Your final summary cites facts that cannot be found in the source. What in the pipeline design likely caused this, and how do you fix it?

<details>
<summary>Answers</summary>

1. Send the whole document in one call, placed first and wrapped in tags, and use prompt caching so the 20 questions reuse the cached document prefix. Chunking is unnecessary.
2. Map-reduce with extraction in the map step: chunk on page or invoice boundaries, run chunks in parallel (or via the Batches API for non-urgent work) with a cheap model, and merge the structured results in code or a small reduce step. Retry failed chunks individually.
3. Free-form summaries of summaries drop locators and compound distortions. Make the map step extract structured facts with verbatim quotes and page references, carry them through the reduce step, and validate that cited quotes exist in the source.
</details>

## Key takeaways

- Count tokens first; if it fits, use one call plus caching.
- Chunk on structure, with overlap and metadata.
- Map-reduce is parallel and cheap but loses cross-chunk context; refine keeps context but is sequential.
- Extract with locators rather than summarizing loosely, so results stay verifiable.
- Handle partial failures explicitly, and use retrieval instead when the task is a targeted question over a large corpus.
