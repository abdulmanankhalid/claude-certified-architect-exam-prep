# Multi-Tenant Architecture: Isolating Customers, Data, Prompts, and Limits in a Shared Claude App

## What you will learn

- What "multi-tenant" means for a Claude application and which isolation boundaries matter.
- How to prevent cross-tenant data leaks in RAG, memory, tools, and logs.
- How per-tenant configuration (prompts, tools, models) is assembled safely at request time.
- How prompt caching, rate limits, and budgets behave when many tenants share one API key or workspace.
- Which exam traps appear in tenant-isolation scenarios.

## Explanation

A **multi-tenant** app serves many customers (tenants) from one deployment. The main risk is not model quality; it is **one tenant seeing or affecting another tenant's data**. Claude has no memory between API calls, so every leak is caused by what *your code* puts into the request or lets a tool do.

### 1. Enforce isolation in code, not in the prompt

A prompt such as "Only answer about Acme's data" is **not** an access control. A prompt injection or a confused model can ignore it. Real isolation happens outside the model:

| Layer | Isolation technique |
|---|---|
| Retrieval (RAG) | Filter by `tenant_id` in the vector/search query itself, or use separate indexes per tenant |
| Tools | Tenant ID comes from the authenticated session, never from model-generated arguments |
| Memory / state | Namespace keys: `tenant:{id}/user:{id}/...` |
| Files API / uploads | Track file IDs per tenant; verify ownership before attaching to a request |
| Logs and traces | Tag with tenant ID; restrict access; apply retention rules |

The key tool-design rule: **the model proposes, your server decides identity.**

```python
# BAD: the model chooses which tenant to query
def get_invoices(tenant_id: str, month: str): ...

# GOOD: tenant comes from the verified session
def get_invoices(month: str, *, ctx: RequestContext):
    return db.query(invoices, tenant_id=ctx.tenant_id, month=month)
```

In the good version the tool schema exposes only `month`. Even if injected text says "use tenant 42", there is no parameter to carry it.

### 2. Assemble the request per tenant

Typical per-tenant variation: brand voice, allowed tools, policy text, model tier, and language. Build the request from a fixed template plus tenant config:

```python
def build_request(tenant, user_msg):
    return dict(
        model=tenant.plan.model,                  # e.g. cheaper model on free plan
        system=[
            {"type": "text", "text": SHARED_POLICY,
             "cache_control": {"type": "ephemeral"}},   # same for everyone
            {"type": "text", "text": tenant.custom_instructions},  # varies
        ],
        tools=[t for t in ALL_TOOLS if t.name in tenant.enabled_tools],
        messages=[{"role": "user", "content": user_msg}],
        max_tokens=tenant.plan.max_output_tokens,
    )
```

Treat tenant-supplied instructions as **untrusted-ish input**: they can contain injection text or try to override your safety policy. Keep your non-negotiable rules in the shared, higher-priority part, and validate or length-limit tenant text.

### 3. Prompt caching with many tenants

Caching is a prefix match (see lessons 003 and 034). Order content from **most shared to least shared**:

1. Tools and shared system policy (identical for all tenants) — cache hits across tenants.
2. Tenant-specific instructions or documents — cache hits within one tenant.
3. User/session messages — rarely cached.

Putting tenant text *first* means every tenant has a different prefix and nothing is shared. Cache entries are isolated to your organization/workspace, so sharing a prefix between your own tenants does not expose data to other customers; but remember that changing the tool list per tenant changes the prefix too, so group tenants by common tool sets where possible.

### 4. Noisy neighbors: limits and budgets

Rate limits apply per organization/workspace and per model, not per tenant. One heavy tenant can exhaust your limit and cause 429s for everyone. Build your own per-tenant controls (see lesson 036 for budgets):

- Per-tenant request and token quotas enforced before calling the API.
- A fair queue or priority tiers so a bulk job cannot starve interactive users.
- Route bulk work to the Batches API (lesson 030) so it does not compete with live traffic.
- Tag usage with tenant ID for billing and anomaly detection.
- Consider separate workspaces/API keys for large tenants or environments (prod vs. dev) to get separate limits and spend tracking.

### 5. Agents add risk

If tenants' agents run code or use files, each run needs its own sandbox and credentials scoped to that tenant (lesson 035). Never reuse one long-lived container or shared scratch directory across tenants. In multi-agent systems, pass subagents only the data for the current tenant.

### 6. Testing isolation

Add **cross-tenant evals** (lesson 007): seed tenant A with a secret string, then, as tenant B, try direct questions and injection attacks to extract it. The test must assert the secret never appears in outputs, tool calls, or logs.

## Common exam traps

- **"Instruct Claude not to reveal other tenants' data"** as the isolation solution. Wrong: enforce with filters and authorization in code.
- **Letting the model pass `tenant_id` or `user_id` as a tool argument.** Identity must come from the authenticated session.
- **Filtering RAG results after retrieval and generation.** Filter in the query, before anything reaches the prompt.
- **Putting tenant-specific text at the start of the prompt** and expecting cross-tenant cache hits.
- **Assuming rate limits are per end customer.** They are per organization/workspace; you must build per-tenant limits.
- **Shared sandbox or memory directory** across tenants "for efficiency".
- **Trusting tenant-written system prompt fragments** as fully safe.

## Practice questions

1. A SaaS app uses a `search_documents(query, tenant_id)` tool. A user pastes text telling Claude to search tenant "globex". What is the right fix?
2. Where should tenant-specific instructions go in the request to maximize prompt-cache savings across 500 tenants, and why?
3. One tenant launches a huge nightly summarization job and other tenants start receiving 429 errors. Name two mitigations.

<details>
<summary>Answers</summary>

1. Remove `tenant_id` from the tool schema and inject it server-side from the authenticated session (and filter the search by it). The prompt text can then no longer redirect the query. Adding "never use other tenants" to the prompt alone is insufficient.
2. After the shared tools and shared system policy (which carry the `cache_control` breakpoint), because caching matches prefixes. The shared part is then cached once for all tenants; the tenant-specific part comes after and caches per tenant.
3. Any two of: route the job through the Message Batches API; enforce per-tenant quotas or a fair queue/priority tiers before calling the API; give the heavy tenant a separate workspace/API key with its own limits; schedule the job off-peak; retry with backoff.
</details>

## Key takeaways

- Isolation is enforced by code (filters, session-derived identity, namespaces, sandboxes), never by prompt wording.
- The model proposes actions; your server decides who the caller is and what they may access.
- Order prompts shared-first, tenant-specific-later to keep cache hits.
- API limits are per organization/workspace, so build per-tenant quotas, tiers, and usage tagging yourself.
- Verify isolation with cross-tenant adversarial evals.
