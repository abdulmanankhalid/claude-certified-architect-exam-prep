# Async Job Architecture: Serving Long-Running Claude Tasks Without Timeouts

## What you will learn

- Why long Claude and agent tasks should not run inside a single HTTP request
- The submit, poll or push, and fetch pattern, with job states and idempotency keys
- How to report progress, support cancellation, and resume after a crash
- How to choose between streaming, async jobs, and the Batch API
- How to keep results, retries, and costs safe in an async design

## The problem: requests have deadlines

A chat reply streams in seconds. An agent that reads a repository, calls ten tools, and writes a report can run for minutes. Load balancers, API gateways, browsers, and serverless functions usually cut connections after 30 to 300 seconds. If the work lives inside the request, a timeout kills the job, and the user has no way to find the result.

The fix is to **separate accepting the work from doing the work**.

## The core pattern: submit, work, fetch

```text
client -> POST /jobs (Idempotency-Key) -> 202 Accepted {job_id}
                |
                v
            job store (queued) -> queue -> worker -> Claude API / tools
                                                |
client <- GET /jobs/{id}  or webhook / SSE <----+  (status, progress, result)
```

1. **Submit.** The API validates input, stores a job record, enqueues it, and returns `202 Accepted` with a `job_id` immediately.
2. **Work.** A worker pulls the job, runs the agent loop (lesson 004), and updates the job record as it goes.
3. **Deliver.** The client learns the outcome by polling, by server-sent events, or by a webhook.

```python
@app.post("/jobs")
def submit(req, idempotency_key: str = Header(...)):
    job = store.get_or_create(key=idempotency_key, input=req.json())  # same key -> same job
    if job.is_new:
        queue.enqueue(job.id)
    return Response(status_code=202, body={"job_id": job.id, "status": job.status})
```

## Job states

Keep a small, explicit state machine in durable storage, not in worker memory:

| State | Meaning |
|---|---|
| `queued` | Accepted, waiting for a worker |
| `running` | A worker holds a lease on it |
| `succeeded` | Result stored |
| `failed` | Retries exhausted or non-retryable error |
| `cancelled` | User or system stopped it |

Store the input, the model and prompt version (lesson 039), token usage (lesson 036), timestamps, and the final result or error. This record is also your audit and debugging trail (lesson 021).

## Idempotency: retries must not duplicate work

Clients retry submissions after network errors, and queues deliver messages at least once. Without protection you pay twice and may repeat side effects.

- **Idempotency key on submit.** The same key returns the existing job instead of creating another.
- **Idempotent tool calls.** Side-effecting tools (send email, create ticket) take their own idempotency keys (lesson 038).
- **Lease with heartbeat.** A worker takes a time-limited lease and renews it. If the worker dies, the lease expires and another worker picks the job up. Two workers must never both own a job.

## Progress, cancellation, and resumption

- **Progress.** Write coarse milestones ("3 of 8 files reviewed") to the job record. Do not expose raw reasoning. Stream these over SSE or let clients poll.
- **Cancellation.** Set a `cancel_requested` flag. The worker checks it between loop iterations (between model calls and tool calls) and stops cleanly. Cancelling mid-call is not guaranteed, so a small amount of extra cost is normal.
- **Resumption.** Checkpoint after each completed step: message history, tool results, and a step counter (lessons 022 and 048). After a crash, the new worker resumes from the last checkpoint instead of restarting from zero.
- **Limits.** Enforce a max iteration count, a token budget, and a wall-clock timeout per job (lesson 036) so a stuck job cannot run forever.

## Delivering the result

| Method | Good for | Watch out for |
|---|---|---|
| Polling `GET /jobs/{id}` | Simplest, works everywhere | Use backoff and a `Retry-After` hint, not tight loops |
| SSE or WebSocket | Live progress in a UI | Reconnects must resume from a last-event id |
| Webhook | Server-to-server | Sign payloads, retry on failure, make receivers idempotent |

For webhooks, send only the `job_id` and status. The receiver fetches the full result from your authenticated API, so sensitive data does not travel in the callback (lesson 040).

## Choosing: streaming vs. async job vs. Batch API

- **Streaming in one request**: the user is waiting and the task finishes within the connection limit.
- **Async job (this lesson)**: the task is long or multi-step, but the user or system still wants the result soon. You control priority and progress.
- **Message Batches API** (lesson 030): thousands of independent requests, no one waiting, results within hours, at a lower price.

These combine. An async worker can call the Batch API for bulk sub-tasks, or stream from Claude internally while the outer interface is a job.

## Common exam traps

- **Raising the HTTP timeout to "fix" long tasks.** Proxies, browsers, and serverless runtimes have their own limits, and a dropped connection loses the work. Use async jobs.
- **Keeping job state in worker memory.** A restart loses it. Use durable storage.
- **No idempotency key.** Client retries and at-least-once queues create duplicate jobs and duplicate side effects.
- **Confusing async jobs with the Batch API.** The Batch API is a discounted bulk endpoint with relaxed latency, not a general job system for interactive agents.
- **Restarting a failed job from scratch.** Checkpoint so you resume and avoid repeating paid steps.
- **Putting full results or PII in webhook payloads.** Send an id and fetch over an authenticated call.
- **Unbounded jobs.** Without iteration, token, and time limits, one bad job can burn the budget.

## Practice questions

<details>
<summary>Question 1: A document-analysis agent takes 4 to 6 minutes. Users on the web app see gateway timeouts, and some resubmit, so the same document is processed twice. What architecture changes fix both problems?</summary>

**Answer:** Move to an async job design. `POST /jobs` stores the job, enqueues it, and returns `202` with a `job_id`. A worker runs the agent and the client polls or listens over SSE. Require an idempotency key on submit so a resubmission returns the existing job instead of creating a second one. Raising the gateway timeout would not fix the dropped connections and duplicates.
</details>

<details>
<summary>Question 2: A worker crashes at step 7 of a 10-step agent run. How do you recover without paying for steps 1 to 6 again or repeating side effects?</summary>

**Answer:** Checkpoint message history, tool results, and the step counter to durable storage after each step. The job's lease expires when the worker stops heartbeating, and another worker resumes from the last checkpoint. Side-effecting tools use idempotency keys so a re-executed step does not send a second email or create a second ticket.
</details>

<details>
<summary>Question 3: You need to process 50,000 independent product descriptions overnight at the lowest cost, and separately let users run a 3-minute research agent on demand. Which approach fits each?</summary>

**Answer:** The 50,000 descriptions fit the Message Batches API: independent requests, no one waiting, lower price. The on-demand research agent fits an async job with progress updates, cancellation, and checkpoints, because a user expects results within minutes and needs control. Both could share the same job store and cost tracking.
</details>

## Key takeaways

- Do not run long agent work inside one HTTP request. Accept the job, return `202`, and process it in a worker.
- Keep job state in durable storage with explicit states, versions, usage, and results.
- Use idempotency keys on submit and on side-effecting tools, and use leases with heartbeats for workers.
- Checkpoint each step so crashes resume instead of restarting. Support cancellation between steps.
- Deliver results by polling, SSE, or signed webhooks that carry ids rather than data.
- Pick streaming for short interactive tasks, async jobs for long ones, and the Batch API for bulk offline work. Always bound iterations, tokens, and time.
