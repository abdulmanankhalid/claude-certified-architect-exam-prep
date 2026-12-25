# Designing Agent Skills: SKILL.md, Progressive Disclosure, and Skills vs. CLAUDE.md, Subagents, and MCP

## What you will learn

- How a skill is structured (`SKILL.md`, frontmatter, bundled files) and how it is loaded in three levels.
- Why the `description` field is the most important line in a skill.
- How to bundle scripts and reference files so context stays small.
- How to choose between a skill, CLAUDE.md, a subagent, a hook, and an MCP server.
- How to restrict, test, and govern skills in a team.

## Explanation

Lesson 013 introduced skills briefly. This lesson goes deeper into **designing** them. A skill is a folder of instructions, and optionally scripts and reference files, that Claude loads **only when it is relevant**. It packages a repeatable procedure without paying for it in every conversation.

### Anatomy

```
.claude/skills/pdf-report/
├── SKILL.md          # required: frontmatter + main instructions
├── REFERENCE.md      # optional: detailed docs, read only if needed
├── templates/
│   └── report.md
└── scripts/
    └── validate.py   # executed, not read into context
```

```markdown
---
name: pdf-report
description: Generate a formatted PDF report from CSV data. Use when the user asks for a report, summary PDF, or export of tabular data.
allowed-tools: Read, Bash(python scripts/validate.py:*)
---

# PDF report

1. Validate the input: `python scripts/validate.py <file>`
2. Fill `templates/report.md` with the results.
3. For edge cases (merged cells, multi-sheet), read REFERENCE.md.
```

Skills can live in a personal folder (`~/.claude/skills/`), in the project (`.claude/skills/`, shared through git), or ship inside a plugin (lesson 050).

### Progressive disclosure: three levels

| Level | What is loaded | When | Cost |
|---|---|---|---|
| 1. Metadata | `name` + `description` | Always, at startup | A few dozen tokens per skill |
| 2. Instructions | The body of `SKILL.md` | When Claude decides the skill matches the task | Under a few thousand tokens |
| 3. Resources | Bundled files and script output | Only when the instructions point to them | Effectively unlimited |

This is the same idea as just-in-time retrieval from lesson 047. You can install many skills because only the short metadata of each one sits in context. Scripts are especially efficient. Claude runs `validate.py` and sees only its output, not its source code.

### The description decides everything

Claude chooses a skill by reading its `description`. If the description is vague, the skill is never triggered, or it triggers at the wrong time.

- Weak: `Helps with documents.`
- Strong: `Extract tables from PDF files and convert them to CSV. Use when the user mentions PDFs, tables, or data extraction.`

A good description states **what** the skill does and **when** to use it. Write it in the third person, and include the words users are likely to say.

### Writing good instructions

- Keep `SKILL.md` short, and split long material into separate files that are linked one level deep. Chains of files that reference other files lead to partial reads.
- Give a procedure (numbered steps), not an essay.
- Set the degree of freedom to match the risk. Use loose guidance for flexible tasks, such as code review. Use an exact script for fragile tasks, such as a database migration.
- Put deterministic work in scripts. This is cheaper, faster, and more reliable than asking the model to re-derive it each time.
- Include a verification step, such as running a check or comparing against a template.

### Skill, or something else?

| Need | Best fit |
|---|---|
| Facts that must apply to every session (build commands, conventions) | CLAUDE.md |
| A procedure needed only for some tasks | Skill |
| A guarantee that something always happens (format after each edit, block `rm -rf`) | Hook (lesson 055) |
| A separate context window, or parallel specialist work | Subagent (lesson 009) |
| Live access to an external system (tickets, database) | MCP server (lesson 005) |
| Reusable prompt you type explicitly | Slash command |

These can be combined. For example, an MCP server provides the *access* to your ticketing system, and a skill teaches Claude *how your team triages* tickets.

### Governance and safety

Treat a skill like code you install. It can instruct Claude to run commands and can bundle scripts.

- Only install skills from sources you trust, and review the bundled scripts.
- Use `allowed-tools` to limit what a skill may do without prompting.
- Keep project skills in version control and review changes in pull requests.
- Test a skill like a prompt (lesson 039). Run realistic tasks with and without the skill and check that it triggers, and that it does not trigger on unrelated requests.

## Common exam traps

- **"Put everything in CLAUDE.md."** CLAUDE.md is loaded every session. Task-specific procedures there waste context. Use a skill.
- **"The skill body is always in context."** Only the metadata is. The body loads on a match, and bundled files load on demand.
- **"A vague description is fine because Claude will figure it out."** Selection depends on the description. A vague one means missed triggers.
- **"A skill guarantees the step runs."** A skill is guidance that Claude chooses to follow. Guarantees require a hook or a permission rule.
- **"Scripts consume tokens for their full source."** Executed scripts add only their output to context.
- **"Skills are safe because they are just text."** They can direct commands and ship executables, so they need review.

## Practice questions

1. A team has a 3,000-token procedure for preparing release notes that is needed about once a week. Where should it live, and why?
2. A skill exists for generating invoices, but Claude never uses it when users say "make me a bill for this client". What is the most likely fix?
3. Your compliance team requires that a license-header check runs after every file edit, with no exceptions. Is a skill appropriate?

<details>
<summary>Answers</summary>

1. In a **skill**. Only its short metadata is always loaded. The full procedure loads when someone asks for release notes, so the other sessions don't pay 3,000 tokens. Putting it in CLAUDE.md would charge every session for it.
2. Improve the **description**. Add the user's vocabulary ("invoice, bill, charge, client billing") and an explicit "Use when..." clause. The body of the skill isn't read until the description matches.
3. No. A skill is advisory, because Claude decides whether to apply it. A guaranteed, per-edit check needs a **PostToolUse hook**. A skill could still document the license policy.

</details>

## Key takeaways

- Skills use three-level progressive disclosure: metadata always, instructions on match, resources on demand.
- The `description` (what + when) controls triggering, so write it carefully.
- Keep `SKILL.md` short, link to reference files, and put deterministic work in scripts.
- Choose by need: CLAUDE.md for always-on facts, skills for on-demand procedures, hooks for guarantees, subagents for isolation, MCP for access.
- Review and test skills like code and prompts, and restrict their tools.
