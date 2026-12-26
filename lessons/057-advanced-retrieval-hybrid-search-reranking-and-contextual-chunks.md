# Advanced Retrieval: Hybrid Search, Reranking, Contextual Chunks, and Agentic Search

## What you will learn

- Why plain embedding search fails, and how hybrid (semantic + keyword) search fixes it
- How reranking turns a wide, cheap first pass into a precise short list
- How contextual chunking (adding a short situating blurb to each chunk) improves recall
- When to let the agent search iteratively instead of retrieving once
- How to measure retrieval quality with recall@k and diagnose failures

## Explanation

Lesson 015 covered the basic RAG pipeline: chunk, embed, retrieve, generate. This lesson is about what to do when that pipeline returns the wrong chunks. The key idea: **most bad RAG answers are retrieval failures, not generation failures.** If the right passage is not in the prompt, Claude cannot use it.

### 1. Why embeddings alone fall short

Embeddings match *meaning*. They are weak at exact tokens: error codes (`ERR_4012`), product SKUs, names, function names, ticket IDs. A query for "ERR_4012" may return chunks about errors in general.

Keyword search (BM25) is the opposite: great at exact tokens, blind to paraphrase ("cancel my plan" vs. "terminate subscription").

**Hybrid search** runs both and merges the ranked lists. A common merge is Reciprocal Rank Fusion (RRF):

```python
def rrf(rankings, k=60):
    scores = {}
    for ranking in rankings:            # e.g. [semantic_ids, bm25_ids]
        for rank, doc_id in enumerate(ranking):
            scores[doc_id] = scores.get(doc_id, 0) + 1 / (k + rank + 1)
    return sorted(scores, key=scores.get, reverse=True)
```

RRF uses ranks, not raw scores, so you do not need to normalize incompatible score scales.

### 2. Two-stage retrieval: retrieve wide, rerank narrow

First-stage search is fast but coarse. A **reranker** (a cross-encoder model, or Claude itself) reads the query and each candidate together and scores relevance more precisely.

```
query -> hybrid search (top 100) -> reranker -> top 5 -> Claude prompt
```

Why not just retrieve 5? Because the right chunk may be ranked 30th by the first stage. Retrieving wide protects **recall**; reranking restores **precision**. Passing the top 5 instead of the top 100 also saves tokens, lowers latency, and reduces the "lost in the middle" effect where models under-use mid-prompt content.

Using Claude (a small model such as Haiku) as a reranker is easy: give it the query plus numbered candidates and ask for IDs in relevance order as JSON. It costs extra tokens and latency, so use a dedicated reranker or cache candidates when volume is high.

### 3. Contextual chunking

A chunk often loses meaning when cut from its document. Example chunk: "Revenue grew 3% over the previous quarter." Which company? Which quarter? Neither embeddings nor BM25 can tell.

**Contextual retrieval** prepends a short, LLM-generated blurb to each chunk *before indexing*:

```
Context: ACME Corp Q2 2025 earnings report, results section.
Revenue grew 3% over the previous quarter.
```

You generate the blurb once per chunk at ingestion time by giving Claude the whole document plus the chunk. Because the same document is sent repeatedly, **prompt caching** (lesson 003/034) makes this cheap: cache the document, vary only the chunk. This is an ingestion-time cost, paid once, not per query.

Other chunking levers: split on structure (headings, functions) rather than fixed character counts, use modest overlap, and store metadata (source, date, section) for filtering.

### 4. Metadata filters and query rewriting

- **Filter before searching** when you know the scope: tenant, product, date range, document type. Filtering is cheaper and safer than hoping similarity picks the right subset. (For multi-tenant apps, tenant filtering is a security control; see lesson 037.)
- **Rewrite the query.** Users write "what about the second one?" A rewrite step uses conversation history to produce a standalone query. For broad questions, generate several sub-queries and merge results.

### 5. Agentic search: retrieval as a loop

Single-shot retrieval fails on multi-hop questions ("Which team owns the service that caused last week's outage?"). Give Claude a `search` tool and let it iterate: search, read results, refine, search again (the agentic loop from lesson 004).

| Approach | Best for | Cost |
|---|---|---|
| Single-shot RAG | Simple lookups, low latency | Lowest |
| Hybrid + rerank | Large corpora, precision matters | Moderate |
| Agentic search | Multi-hop, exploratory questions | Highest, variable |

Set a maximum number of searches, and have the agent report when it found nothing rather than guess (lesson 033).

### 6. Measuring retrieval

Evaluate retrieval separately from generation (lesson 007):

- **Recall@k**: for a labeled question, is the gold chunk in the top k?
- **MRR / precision@k**: how high is it ranked?
- Build a small labeled set (50 to 200 real questions with the correct source chunk) and re-run it whenever you change chunk size, embeddings, or reranker.

Diagnose in order:

1. Gold chunk not in top 100 -> indexing/chunking/query problem (add hybrid, contextual blurbs, rewrite).
2. In top 100 but not top 5 -> ranking problem (add or tune reranker).
3. In top 5 but answer still wrong -> generation/prompt problem (grounding instructions, citations).

## Common exam traps

- **Blaming the model first.** If the answer is wrong, check whether the right chunk was retrieved before changing the prompt or the model.
- **Embeddings are not enough for identifiers.** Exact codes, names, and SKUs call for keyword/hybrid search.
- **Reranking replaces first-stage search.** No: it reorders a candidate set; it cannot surface documents the first stage missed.
- **Stuffing more chunks always helps.** More context raises cost and can bury the relevant passage; recall and precision must be balanced.
- **Contextual blurbs generated at query time.** They are generated at ingestion, once per chunk, and cached-document prompting keeps that cheap.
- **Agentic search as the default.** It is powerful but slower and costlier; use it only when single-shot retrieval cannot answer the question.
- **Skipping metadata filters** in multi-tenant systems, which risks cross-tenant leakage.

## Practice questions

1. Users searching a support knowledge base for "error E-2291" get generic error-handling articles. The embedding search is otherwise fine. What is the best fix?
2. Your labeled eval shows the gold chunk is in the top 50 results 95% of the time but in the top 5 only 60% of the time. Which change targets this gap?
3. A chunk reads "The limit was raised to 500 requests." and is never retrieved for questions about a specific product's API limit. What indexing-time technique helps, and how do you keep its cost low?

<details>
<summary>Answers</summary>

1. Add keyword (BM25) search and merge with the semantic results (hybrid search, e.g. via RRF). Embeddings are weak at exact identifiers; keyword matching handles `E-2291` directly.
2. Add or improve a reranker: retrieve the top 50, rerank, and pass the top 5. Recall at 50 is already high, so the problem is ranking precision, not coverage.
3. Contextual chunking: prepend a generated blurb naming the product and document section before embedding/indexing. Keep cost low by generating blurbs once at ingestion and using prompt caching on the shared document so only the chunk varies per call.

</details>

## Key takeaways

- Diagnose RAG failures by stage: recall (was it retrieved?), ranking (was it near the top?), generation (was it used?).
- Hybrid search combines semantic meaning with exact-match strength; RRF merges ranked lists without score normalization.
- Retrieve wide, rerank narrow: protects recall, then restores precision and saves tokens.
- Contextual chunking adds situating context at ingestion time; prompt caching keeps it affordable.
- Use metadata filters and query rewriting; filters are also a security boundary in multi-tenant systems.
- Agentic search handles multi-hop questions at higher cost; cap iterations and allow "not found".
- Measure with labeled questions and recall@k before and after every retrieval change.
