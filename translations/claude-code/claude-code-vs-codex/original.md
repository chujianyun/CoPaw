# Claude Code and Codex are not the same tool

32,155 benchmark trials. Scores within 3 points. Most teams still treat these AI agent CLIs as interchangeable — then burn 40-60% more correction rounds when the wrong config ships.

The problem is not the model. It is the control plane. One persists memory across sessions and enforces rules through hooks. The other sandboxes everything, blocks the network, and resets on every run.

Same terminal with a hidden architectural split.

**The exact config breakdown below, the trust model that changes everything, and the 6 defaults checklist to fix on day one.**

## What they are

Terminal-native AI coding agents. Not IDE plugins. Not chatbots.

> **Claude Code** is Anthropic's CLI. Opus 4.6, 1M token context window. Reads your filesystem directly. Ships a 5-layer config stack: CLAUDE.md hierarchy, hooks, skills, MCP servers, subagents. Persistent memory across sessions. 5.2M VS Code installs as of February 2026.

> **Codex** is OpenAI's CLI, built in Rust. GPT-5.3-Codex and GPT-5.4. Runs inside a sandbox with network disabled by default. Three approval modes: suggest, auto-edit, and full-auto. 4.9M VS Code installs on the same date.

The benchmarks are a wash. SWE-bench Verified: Opus 4.6 at 80.8%, GPT-5.2 at 80.0% — top 5 within 1.3 points. Terminal-Bench 2.0: Codex CLI 77.3%, Opus 4.6 74.7%.

The difference is not the model. It is the control plane.

Save this article to your bookmarks.

## The config surface

**Claude Code layers markdown files:**

```text
~/.claude/CLAUDE.md          # global rules (all projects)
./CLAUDE.md                  # project rules (per repo)
./src/CLAUDE.md              # subfolder overrides
.claude/settings.json        # permissions, MCP servers
```

Plus skills (auto-detected markdown), hooks (pre/post command automation), and MCP servers. No size limit on CLAUDE.md. Reloads every turn.

**Codex uses a parallel system:**

```text
~/.codex/instructions.md     # global rules
codex.md or AGENTS.md        # project rules (walks directory tree)
~/.codex/config.toml         # model, approval policy, sandbox
```

Also supports Agent Skills (SKILL.md with optional scripts) and MCP servers via STDIO or streaming HTTP. Hard constraint: project_doc_max_bytes defaults to 32 KiB. Exceed it, and your instructions get truncated silently.

The enforcement gap matters. Claude Code's CLAUDE.md compliance sits around 70% — the model follows most rules, ignores some. Hooks hit 100% because they execute as shell commands, not suggestions. Codex's enforcement comes from the sandbox itself. The model cannot violate filesystem or network restrictions, no matter what the instructions say.

Two trust architectures. Configuring one like the other produces bad results.

## Trust and execution models

This is the core split.

> **Claude Code** runs trust-by-default within the permissions you set. Reads and writes your filesystem directly. You scope access through .claude/settings.json allowlists. Wider risk surface. Higher throughput.

> **Codex** runs sandbox-first. macOS uses Seatbelt profiles. Linux uses Landlock. The network is blocked by default, even in full-auto.

The three modes:

- **suggest**: proposes changes; you apply them
- **auto-edit**: applies file edits, asks before commands
- **full-auto**: runs everything inside the sandbox, still no network

Mental model:

> Claude Code is an agent with guardrails.
>
> Codex is a sandbox with an approval gate.

The failure modes split accordingly. Claude Code drifts when context gets stale. After turn 30, compaction drops critical instructions, and the agent contradicts earlier decisions. Codex stalls when it needs info outside the sandbox — a dependency it cannot fetch, docs it cannot reach, an API it cannot call.

Knowing your failure mode determines which tool fits the task.

# 6 defaults to change on day one

## Claude Code

**1. Split CLAUDE.md into layers.** Global conventions in ~/.claude/CLAUDE.md. Project rules in ./CLAUDE.md. Subsystem knowledge in subfolder files. A single 400-line file causes the model to deprioritize instructions at the bottom.

**2. Use /clear between unrelated tasks.** Mixed context causes drift. Finish the refactor, clear, then debug the test failure. Auto-memory persists what matters. Stale context does not.

**3. Use Sonnet for simple tasks.** Opus costs 1.67x more per token. Typo fixes and one-file changes do not need that reasoning depth. Save Opus for multi-file refactors.

## Codex

**4. Start with auto-edit, not full-auto.** Review the first 20 edits. Learn the model's tendencies. Identify where your AGENTS.md needs more specificity before removing the gate.

**5. Write a real AGENTS.md.** Without project context, Codex guesses at conventions. Teams report 40-60% fewer corrections with well-configured instructions. The 32 KiB limit is generous. Use it.

**6. Keep tasks atomic.** The sandbox resets between runs. Multi-step chains need explicit state handoff. If the workflow requires memory of 3 tasks ago, use Claude Code instead.

## When to use which

**Claude Code when you need:** multi-file refactors, codebase exploration, memory across tasks, and MCP orchestration. Anything where understanding the full project context produces better decisions.

**Codex when you need:** isolated bug fixes, code review with containment, strict approval workflows, locked-down filesystem access. Tasks where starting clean is a feature.

**Both together:** Claude Code for architecture and planning. Codex for sandboxed execution of the plan. Agent Skills are portable across both tools and Cursor.

**Decision rule:** If the agent needs to remember yesterday, Claude Code. If it needs to forget everything, Codex.

## Shared guidelines

**Write your config file first.** Both tools perform dramatically better with project context. This is the highest-leverage action most developers skip.

**Keep instructions under 200 lines.** Both re-read them every turn. Bloat dilutes the important rules.

**One task per session.** Context pollution is the top failure mode for both. Finish, commit, start fresh.

**Review before trust.** SWE-bench in the low 80s means roughly 1 in 5 tasks still produces wrong output. Verify the diff.

## The real basics

Most guides start with installation. Wrong starting point.

The basics are: understand which control plane you operate. Configure it for your codebase. Know the failure mode you are exposed to.

Pick one. Configure it properly. Ship something this week.
