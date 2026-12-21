# Testing Tools and Agent Code Deterministically: Mocks, Record/Replay, and Fault Injection

## What you will learn

- Why most of an agent's code can be tested without calling the model at all
- How to split tests into layers: tool unit tests, contract tests, scripted-model loop tests, and live evals
- How record/replay (cassettes) makes agent tests fast, cheap, and repeatable
- How to inject faults (timeouts, 429s, malformed tool output) to test recovery paths
- How to wire these tests into CI without flaky builds or surprise API bills

## Why this is different from evals

Lessons 007 and 031 cover **evals**: measuring how *good* Claude's behavior is. Evals are statistical, slow, and cost tokens. This lesson covers **software tests** for the code *around* the model: tool functions, the agentic loop, retry logic, and parsers. These should be deterministic, run in seconds, and fail the build when they break.

Rule of thumb: **the model is non-deterministic, but your harness should not be.** If a bug is in your code (wrong argument parsing, a missing `tool_result`), a normal test should catch it, not an eval.

## The test pyramid for a Claude app

| Layer | Calls the model? | What it checks | Runs |
|---|---|---|---|
| 1. Tool unit tests | No | Tool logic, input validation, error messages | Every commit |
| 2. Schema/contract tests | No | `input_schema` matches the function; results fit the format | Every commit |
| 3. Loop tests with a scripted model | No (fake) | Loop control flow, `tool_result` pairing, stop conditions, retries | Every commit |
| 4. Replay tests | No (recorded) | Real model responses still parse and route correctly | Every commit |
| 5. Live smoke tests | Yes, few | The real API and your prompts still work together | Nightly / pre-release |
| 6. Evals | Yes, many | Quality and reliability (lessons 007, 031) | Scheduled / on prompt change |

Layers 1 to 4 are free and deterministic. Keep layers 5 and 6 small and separate.

## Layer 1 and 2: test tools as ordinary functions

A tool is just a function plus a schema. Test both.

```python
def get_order(order_id: str) -> dict:
    if not order_id.startswith("ORD-"):
        return {"is_error": True, "content": "order_id must look like ORD-1234"}
    ...

def test_get_order_rejects_bad_id():
    out = get_order("1234")
    assert out["is_error"] and "ORD-" in out["content"]   # message helps Claude self-correct

def test_schema_matches_function():
    schema = TOOLS["get_order"]["input_schema"]
    assert schema["required"] == ["order_id"]
    # every schema property is a real parameter of the function
    assert set(schema["properties"]) <= set(inspect.signature(get_order).parameters)
```

Also test that error messages are *actionable* (lesson 019): they should tell the model what to change.

## Layer 3: a scripted fake model

Replace the API client with a fake that returns a pre-written sequence of responses. Now you can test the loop precisely.

```python
class ScriptedClient:
    def __init__(self, responses): self.responses = list(responses)
    def create(self, **kwargs):
        self.last_request = kwargs
        return self.responses.pop(0)

def test_loop_returns_tool_result_for_every_tool_use():
    client = ScriptedClient([
        fake_response(stop_reason="tool_use", tool_uses=[("t1", "get_order", {"order_id": "ORD-1"}),
                                                          ("t2", "get_order", {"order_id": "ORD-2"})]),
        fake_response(stop_reason="end_turn", text="Done"),
    ])
    run_agent(client, "check both orders")
    # the second request must contain a tool_result for BOTH ids
    last_user = client.last_request["messages"][-1]
    assert {b["tool_use_id"] for b in last_user["content"]} == {"t1", "t2"}
```

Things worth testing with a scripted model:

- Every `tool_use` id gets a matching `tool_result` (a mismatch is an API 400)
- The loop stops on `end_turn` and also on `max_tokens`, `pause_turn`, and `refusal` handling
- A **max-iterations cap** actually halts a model that keeps requesting tools forever
- Tool exceptions become `is_error: true` results instead of crashing the loop
- Unknown tool names are handled gracefully

## Layer 4: record and replay

Record real API responses once (a "cassette"), then replay them in tests. This catches the case where your fake does not match reality.

```python
# first run, with RECORD=1: call the real API and save the response JSON
# normal runs: load the saved JSON and return it, never touching the network
def create(self, **kwargs):
    key = hash_request(kwargs)            # hash of model + messages + tools
    path = CASSETTES / f"{key}.json"
    if os.getenv("RECORD") and not path.exists():
        path.write_text(real_client.create(**kwargs).model_dump_json())
    return load_response(path)
```

Practical points:

- **Scrub secrets and PII** from cassettes before committing (lesson 040). Never record headers containing API keys.
- Hash only fields that matter. If a timestamp or request id is in the prompt, replay will miss; normalize or exclude it.
- A cassette miss should **fail loudly**, not fall through to the real API. Otherwise CI quietly spends money.
- Re-record deliberately when you change prompts or upgrade models (lesson 027), and review the diff like code.
- Replay tests prove your *code* handles real response shapes. They do **not** prove the model still behaves well. That is the eval's job.

## Fault injection

Recovery code (lessons 016 and 038) is the code that is hardest to exercise by accident, so exercise it on purpose. Wrap the client or tools with a fault injector.

```python
def flaky(fn, failures):
    """Fail with the given exceptions first, then succeed."""
    seq = list(failures)
    def wrapper(*a, **k):
        if seq: raise seq.pop(0)
        return fn(*a, **k)
    return wrapper

def test_retries_429_then_succeeds(monkeypatch):
    sleeps = []
    monkeypatch.setattr(time, "sleep", sleeps.append)       # no real waiting
    client = flaky(ok_client.create, [RateLimitError(retry_after=2), RateLimitError(retry_after=2)])
    assert call_with_retry(client) is not None
    assert sleeps and sleeps[0] >= 2                        # honored retry-after
```

Good faults to inject:

- 429 and 529 (overloaded) with and without `retry-after`
- A timeout *after* a side-effecting tool ran (tests idempotency, lesson 038)
- Tool returns huge output (tests truncation, lesson 047)
- Tool returns malformed JSON or an injection string (lesson 008)
- Model returns invalid structured output (tests validate-and-retry, lesson 033)
- Stream disconnects mid-response (lesson 026)

Inject time too: pass in a fake clock so backoff tests do not sleep.

## Mocking MCP and external systems

For MCP tools (lessons 005 and 029), run a small **fake MCP server** or in-memory stub that implements `tools/list` and `tools/call`. Test that your client handles a tool list that changes, a slow server, and an auth failure. Keep one contract test against the real server in the nightly run to detect drift.

## CI wiring

- Layers 1 to 4 run on every pull request with **no API key available**. If a test needs a key, it is in the wrong layer.
- Live smoke and eval jobs run on a schedule or when prompt files change, with a spend cap (lesson 036) and a dedicated low-privilege key.
- Mark live tests clearly (for example a `live` marker) and skip them by default.
- Make flaky live checks **non-blocking** or use thresholds over several runs, never a single exact-match assertion on model text.
- In Claude Code CI (see `ci-notes.md`), tests that gate a merge should be the deterministic ones.

## Common exam traps

- **"Set temperature to 0 so tests are deterministic."** Lower temperature reduces variance but does not guarantee identical output. Do not assert exact model text in a blocking test; use a fake or replay.
- **Using evals as unit tests.** Evals measure quality statistically. A failing tool-argument parser is a unit test failure, not an eval result.
- **Replay that falls back to the live API on a miss.** This makes CI flaky and costly. A miss should fail.
- **Committing cassettes with PII or keys.** Recorded traffic is data; apply the same redaction rules.
- **Only testing the happy path.** Most production incidents come from retries, partial failures, and malformed output. Test those with fault injection.
- **Mocking so much that nothing real is tested.** Keep a small live smoke layer so API or prompt drift is caught.
- **Believing passing replay tests mean the new model is fine.** Replays pin old responses; model upgrades need re-recording plus evals.

## Practice questions

1. Your loop sometimes sends a request that the API rejects with a 400 saying a `tool_use` block has no matching `tool_result`. Which test layer should catch this, and how?
2. A teammate's CI job calls the real API to check that the agent answers "correctly" using exact string comparison. It fails randomly and costs money. What do you recommend?
3. You want to verify that your agent does not charge a customer twice when a payment tool times out after succeeding. How do you test it?

<details>
<summary>Answers</summary>

1. **Layer 3, loop tests with a scripted model.** Script a response with multiple parallel `tool_use` blocks, run the loop, and assert the next request contains a `tool_result` for every `tool_use_id`. It needs no network and runs on every commit.
2. Split it. Use scripted or replayed responses for deterministic checks of the harness in blocking CI (no API key). Move quality judgment to an eval with a rubric or LLM judge (lessons 007, 041) that runs on a schedule with thresholds over multiple samples, not exact-match on one run. Keep at most a few live smoke tests, non-blocking or nightly, with a spend cap.
3. Use **fault injection**: wrap the payment tool so it performs the charge and then raises a timeout. Run the agent's recovery path and assert that retrying uses the same idempotency key (or checks status first) so only one charge exists in the fake payment backend (lesson 038).

</details>

## Key takeaways

- Test the harness like normal software; reserve the model for evals.
- Use a pyramid: tool tests, contract tests, scripted-model loop tests, replay tests, then a few live smoke tests.
- A scripted fake client lets you assert loop invariants: paired `tool_result`s, stop conditions, iteration caps.
- Record/replay is cheap and realistic, but misses must fail, secrets must be scrubbed, and re-recording is a reviewed change.
- Deliberately inject faults to test retries, idempotency, truncation, and malformed output.
- Deterministic tests gate merges with no API key; live tests are scheduled, capped, and non-blocking.
