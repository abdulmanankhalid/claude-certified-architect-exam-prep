# Long-Running Agents: Multi-Session Harnesses, Progress Files, and Verified Completion

## What you will learn

- Why a task that spans many context windows fails in predictable ways (one-shotting, premature "done")
- The initializer + worker pattern: a setup session, then many small incremental sessions
- How to hand state between sessions with a feature list, a progress file, and git commits
- How to make "done" objective with tests and end-to-end checks instead of the agent's opinion
- Which exam traps appear in "the agent stopped early" or "the agent forgot earlier work" scenarios

## Explanation

### 1. The problem: work longer than one context window

Lesson 010 and 047 showed how to keep a single window healthy. Some jobs (building an app, migrating a codebase, a multi-day research task) cannot fit in one window no matter how well you manage it. Each new session starts with **no memory** of the previous one, like an engineer arriving for a shift with no handover.

Two failure modes are typical:

| Failure | What happens | Cause |
|---------|--------------|-------|
| **One-shotting** | Agent tries to do everything at once, runs out of context mid-feature, leaves half-built, undocumented code | No decomposition |
| **Premature victory** | A later session sees some progress and declares the job finished | No objective definition of done |

The fix is not a bigger window. It is a **harness**: the surrounding structure (prompts, files, scripts) that makes each session resume cleanly.

### 2. The initializer + worker pattern

Use two kinds of session prompts:

1. **Initializer session (runs once).** Sets up the environment: creates the repo, an `init.sh` that starts the app, a structured **feature list**, an empty **progress file**, and a first git commit.
2. **Worker sessions (run many times).** Each one: reads state, picks **one** unfinished item, implements it, verifies it, commits, and updates the progress file.

```text
project/
  init.sh              # how to start the dev environment
  features.json        # the source of truth for scope and status
  progress.md          # human/agent-readable handover notes
  .git/                # checkpoints, revertible
```

```json
[
  {"id": 12, "description": "User can reset password by email",
   "steps": ["open /reset", "submit email", "follow link", "set new password", "log in"],
   "passes": false}
]
```

Design rule: the worker may only change the `passes` field (to `true` after verification). It must not delete or reword features, so the agent cannot "finish" by shrinking the target. JSON is preferred over free-form Markdown here because models are less likely to casually rewrite structured data.

### 3. The start-of-session routine

Every worker session begins the same way:

1. Confirm the working directory.
2. Read `progress.md` and recent `git log`.
3. Read `features.json` and choose the highest-priority item that is not passing.
4. Run `init.sh` and a quick **smoke test** of existing behavior, so a previous session's bug is found *before* new work is stacked on it.

End of session routine: commit with a descriptive message, append a note to `progress.md` (what was done, what is broken, what to do next), and leave the tree in a **clean, mergeable state** (no half-finished edits).

```python
def run_worker_session(client, task_prompt):
    # Fresh context each time; state comes from files, not from memory
    return agent_loop(client, system=WORKER_PROMPT, user=task_prompt)

while any(not f["passes"] for f in load_features()):
    run_worker_session(client, "Continue the project per progress.md.")
    if budget_exceeded():       # lesson 036: hard caps on sessions and spend
        break
```

### 4. Verified completion

The agent's statement "this works" is weak evidence. Require **observable proof** before flipping `passes` to true:

- Run the unit tests and the end-to-end test (for web apps, drive a real browser through the steps, for example with a browser-automation tool or computer use from lesson 025).
- Include a prompt rule such as: "It is unacceptable to remove or edit tests to make them pass."
- Use an independent check where stakes are high: a separate verifier session or a LLM-as-judge (lesson 041) comparing the result against the feature's steps.

The loop's stop condition is then *all features verified*, not *the model stopped calling tools*.

### 5. Choosing the state mechanism

| Mechanism | Strength | Weakness |
|-----------|----------|----------|
| Git history | Revertible checkpoints, shows what changed | Not a summary of intent |
| Progress file | Cheap narrative handover | Can drift or be wrong |
| Structured feature list | Objective status, fixed scope | Needs good initial decomposition |
| Memory tool (lesson 022) | Agent-managed, survives sessions | Needs hygiene; can store wrong facts |
| Compaction (lesson 010) | Continues in the *same* session | Lossy; not a substitute for external state |

Compaction extends one session; a harness spans many. Strong designs use both: compaction inside a session, files and git between sessions.

### 6. Operating long-running agents safely

- **Limits:** cap sessions, tool calls, and spend (lessons 020 and 036). A loop with no budget is a runaway cost.
- **Idempotent steps and resumability:** if a session crashes, the next one must be able to continue from the files alone (lesson 038).
- **Sandbox and least privilege:** unattended agents should run in isolated environments with narrow credentials (lesson 035).
- **Observability:** log per-session summaries and feature pass-rate over time (lesson 021).
- **Checkpoint review:** for risky work, require a human approval at defined milestones (lesson 020).

## Common exam traps

1. **"Use a larger context window so the agent can finish."** Bigger windows delay but do not remove the problem; the exam answer is external state plus incremental sessions.
2. **Letting the agent decide when it is done.** Define completion by tests and a fixed feature list, not by model self-assessment.
3. **Having the agent attempt the whole project in one session.** Work on one feature per session.
4. **Relying only on conversation history or compaction across sessions.** A new session has no history; state must live in files, git, or a memory store.
5. **Allowing the agent to edit the feature list or tests freely.** This lets it redefine success. Restrict edits to the status field.
6. **Leaving the repo dirty at session end.** The next session inherits bugs it cannot trace; require commits and a clean state.
7. **No budget or session cap on an autonomous loop.**

## Practice questions

<details>
<summary>Question 1: An agent builds a web app over several sessions. Session 4 sees a working login page and writes "Project complete," though 30 planned features remain. What harness change best prevents this?</summary>

**Answer:** Create a structured feature list (all features initially `passes: false`) in the initializer session, forbid the worker from removing or rewording entries, and define completion as every feature verified by tests or end-to-end checks. The loop stops on that condition, not on the model's judgment. A bigger window or a more polite prompt does not fix the missing objective definition of done.
</details>

<details>
<summary>Question 2: Each worker session begins by running the app and a smoke test of previously passing features before touching new work. Why?</summary>

**Answer:** A prior session may have left a regression or broken state. Detecting it first prevents the new feature from being built on top of a bug, makes the cause easy to attribute (it predates the current session), and lets the agent fix or revert via git before moving on.
</details>

<details>
<summary>Question 3: A team uses compaction and says it removes the need for progress files and commits. Is that right?</summary>

**Answer:** No. Compaction summarizes within one continuing session and is lossy. A new session starts with an empty context, so it can only recover state from external artifacts such as git history, a progress file, a feature list, or a memory store. Use compaction for length within a session and external state for continuity across sessions.
</details>

## Key takeaways

- Multi-window tasks need a harness: an initializer session, then incremental worker sessions that each handle one item.
- Hand state over through files and git (feature list, progress notes, commits), never through assumed memory.
- Start each session by reading state and smoke-testing; end it clean, committed, and documented.
- "Done" must be objective: fixed scope plus passing tests, with the agent unable to rewrite either.
- Always bound the loop with session, tool-call, and spend limits, and run unattended agents sandboxed.
