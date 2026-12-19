# Claude Code at Team Scale: Plugins, Shared Config, Managed Policy, and Rollout

## What you will learn

- Which Claude Code configuration to share via the repo, which to bundle as a plugin, and which to enforce as managed policy
- How plugins package skills, subagents, slash commands, hooks, and MCP servers for reuse
- How MCP server scopes (local, project, user) differ and why project-scoped servers need approval
- How to roll out Claude Code to a team safely: guardrails first, then autonomy
- Exam traps: confusing "recommended" config with "enforced" config

## Explanation

Lessons 006 and 013 covered the pieces for one developer or one repo: CLAUDE.md, permissions, hooks, skills, subagents. This lesson is about **distribution and governance** across many repos and many people. The key question is always: *should this be a suggestion or a rule, and where does it live?*

### 1. Three layers of sharing

| Mechanism | Lives in | Who gets it | Enforceable? |
|-----------|----------|-------------|--------------|
| Project config (`CLAUDE.md`, `.claude/settings.json`, `.claude/skills/`, `.mcp.json`) | The repo | Everyone who clones that repo | No, users can override locally |
| Plugin | A plugin marketplace (often a git repo) | Anyone who installs it, in any repo | No, it is opt-in |
| Managed settings | A system path set by IT / MDM | Every user on the machine | Yes, highest precedence |

Rule of thumb:

- **Repo-specific knowledge** (build commands, architecture) -> `CLAUDE.md` in the repo.
- **Reusable team workflows across repos** (a code-review skill, a release subagent) -> a plugin.
- **Must-never-happen rules** (block `rm -rf`, deny reading secrets, restrict allowed MCP servers) -> managed settings.

### 2. Plugins

A plugin is a bundle that can contain any mix of:

- slash commands and skills
- custom subagents
- hooks
- MCP server definitions

A marketplace is a catalog (commonly a git repo with a manifest) listing plugins. A team publishes one internal marketplace, and developers install from it. Benefits: one versioned artifact instead of copy-pasting `.claude/` folders into every repo; updates roll out centrally.

Illustrative flow (check current docs for exact commands):

```text
/plugin marketplace add my-org/claude-plugins
/plugin install code-review@my-org
```

Treat plugins like dependencies. They can include **hooks that run shell commands** and MCP servers that run code, so they carry supply-chain risk. Review before installing, pin versions, and host the marketplace in a repo with protected branches.

### 3. MCP server scopes

| Scope | Stored | Shared? |
|-------|--------|---------|
| Local (default) | Your per-project private config | Only you |
| Project | `.mcp.json` committed to the repo | The whole team |
| User | Your user config | You, across all projects |

Project-scoped servers in `.mcp.json` are a convenient way to give a whole team the same tools, but Claude Code asks each user to **approve** them before first use. This prevents a malicious commit from silently launching a server on your machine. Secrets should come from environment variables (for example `${API_TOKEN}` expansion), never be committed in `.mcp.json`.

### 4. Managed settings: the enforcement layer

Managed settings sit at the top of the precedence order (lesson 006) and users cannot override them. Typical uses:

```json
{
  "permissions": {
    "deny": ["Read(./.env)", "Read(~/.aws/**)", "Bash(curl:*)"]
  },
  "allowManagedHooksOnly": false
}
```

Use them to: deny dangerous tools and paths, restrict which MCP servers or plugin marketplaces are allowed, and set org-wide defaults. Exact keys vary by version; know the **concept** (highest precedence, deployed by IT, not overridable) rather than memorizing key names.

Remember lesson 035: permission rules are a policy layer, not a sandbox. For real containment, combine them with OS-level sandboxing and least-privilege credentials.

### 5. A safe rollout plan

1. **Pilot** with a small team in non-production repos. Start in plan or default-permission mode, not auto-approve.
2. **Baseline config**: a shared `CLAUDE.md`, deny rules for secrets, a formatting/test hook.
3. **Package** what worked into a plugin; publish an internal marketplace.
4. **Enforce** the non-negotiables with managed settings.
5. **Measure** usage and cost with attribution (lesson 036) and observability (lesson 021); gather feedback into improvements (lesson 046).
6. **Expand autonomy** (headless/CI runs, lesson 013 and `ci-notes.md`) only for tasks with tests and review gates (lesson 020).

### 6. Hooks vs. CLAUDE.md, revisited at scale

CLAUDE.md instructions are advisory: the model usually follows them but may not. A hook is deterministic code. At team scale, anything auditors care about ("always run the linter", "never edit migrations") belongs in a **hook or deny rule**, delivered via plugin or managed settings, not in prose.

## Common exam traps

- **"Put the rule in CLAUDE.md to enforce it."** CLAUDE.md is guidance. Enforcement needs permissions deny rules, hooks, or managed settings.
- **"Project settings override managed settings."** No. Managed policy has the highest precedence.
- **"Plugins are automatically trusted because they come from the team marketplace."** They still execute hooks and MCP code; review and pin them.
- **"Commit API keys in `.mcp.json` so everyone is set up."** Use environment variable expansion instead.
- **"Skip approval of project MCP servers for convenience."** The approval prompt is a security control.
- **"Enable full auto-approve first, tighten later."** Roll out guardrails first, autonomy later.

## Practice questions

1. A company wants every developer to be unable to read `.env` files with Claude Code, regardless of repo or personal settings. Where should the rule go?
2. A platform team has a code-review skill, a security-review subagent, and a lint hook used in 40 repos. How should they distribute them?
3. A teammate adds an MCP server to `.mcp.json` with a hardcoded token. What are two problems with this?

<details>
<summary>Answers</summary>

1. **Managed settings** with a deny rule for reading `.env`. It has top precedence and cannot be overridden by project or user settings. Repo-level `settings.json` or CLAUDE.md could be bypassed or edited locally.
2. Bundle them into a **plugin** published in an internal marketplace. Developers install one versioned package, and updates roll out centrally. Pin versions and review changes since the plugin includes executable hooks.
3. (a) The secret is committed to version control and exposed to everyone with repo access; use environment variable expansion. (b) Project-scoped servers run code on teammates' machines, so the config needs review, and users must approve it before first use.

</details>

## Key takeaways

- Share by reach: repo config for one repo, plugins for reuse across repos, managed settings for enforcement.
- Plugins bundle skills, subagents, commands, hooks, and MCP servers, and are a supply-chain surface.
- Project MCP servers are team-shared but require per-user approval; keep secrets in environment variables.
- Managed settings have the highest precedence and are the only layer users cannot override.
- Advisory text (CLAUDE.md) is not enforcement; use deterministic hooks and deny rules for must-hold rules.
- Roll out guardrails and measurement first, then expand autonomy.
