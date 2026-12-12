# opencode-agents

Custom [OpenCode](https://opencode.ai) agents: one orchestrator and the workers it delegates to.

## Agents

| Agent | Model | Purpose |
| --- | --- | --- |
| [Orchestrator](agents/Orchestrator.md) | `openai/gpt-6.3-astra#medium` | Primary agent. Plans, splits the request, briefs the workers below, checks their results. |
| [design](agents/design.md) | `openai/gpt-6.3-astra#high` | Architecture, API and data design, UX flows, plans and specs. No code. |
| [dev](agents/dev.md) | `claude-agent/sonnet#high` | Features, bug fixes, debugging, refactors, tests. |
| [audit](agents/audit.md) | `openai/gpt-6.3-astra#high` | Reviews a diff, branch, PR or repo: bugs, security, load, tests, structure, cuts. Read-only. |
| [chores](agents/chores.md) | `openai/gpt-6.1-terra#medium` | Commits, pushes, pulls, merges, conflict resolution, doc rewrites. |
| [web](agents/web.md) | `claude-agent/haiku` | Searches the web, reads pages, reports findings with links. Changes no files. |
| [writer](agents/writer.md) | `claude-agent/opus#low` | Writes or rewrites texts so they read human, or lists the AI writing tics in a text. |

This branch (`mixed`) picks the model per role across Claude and OpenAI. `main` runs Claude only; `openai` runs
OpenAI only.

Models follow quality per role: GPT-6.3 Astra where judgment is the product (planning, design, and reviewing); the
orchestrator runs it at medium, since it takes many short routing turns. Claude Sonnet at high for writing code,
which third-party agentic coding benchmarks put ahead of GPT-6.2 Sol at the same price (December 2026); the audit
then comes from a different model family than the author and does not share its blind spots. GPT-6.1 Terra at medium
for git and doc work, where conflict resolution gains from the larger model; Claude Haiku for web lookups. The writer
runs Opus at low: prose quality needs the larger model, not long reasoning.

`writer` loads the [`human-writing`](skills/human-writing/SKILL.md) skill. `install.ps1` installs it with the agents.

## Use

Pick `Orchestrator` as the session's agent and ask for the whole task. It sends each part to the worker whose
description fits, and does a part itself when none fits or when it is too small to brief (a one-line edit, the commit).
The workers are subagents only, so the agent picker shows just `Orchestrator`.

## Install

Copy the agent files and the skills they use into your global OpenCode folder:

```powershell
./install.ps1
```

Or by hand: copy `agents/*.md` to `~/.config/opencode/agents/` and each folder in `skills/` to
`~/.config/opencode/skills/`. OpenCode picks them up without a restart.

Models use the `claude-agent` and `openai` providers: connect both in OpenCode first. If your plan lacks GPT-6.3
Astra, use `openai/gpt-6.2-astra`. Edit the `model:` line in each file if you use another provider.

## Add an agent

1. Write `agents/<name>.md` (frontmatter + system prompt, see the [agents docs](https://opencode.ai/v2/docs/agents)).
   Its `description` is what the orchestrator routes by: say what it does and its model.
2. Add a row to the table above.
3. Run `./install.ps1`. It adds the agent to the orchestrator's allowed subagents, then installs everything.
