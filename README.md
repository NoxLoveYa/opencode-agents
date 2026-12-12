# opencode-agents

Custom [OpenCode](https://opencode.ai) agents: one orchestrator and the workers it delegates to.

## Agents

| Agent | Model | Purpose |
| --- | --- | --- |
| [Orchestrator](agents/Orchestrator.md) | `openai/gpt-6.3-astra#medium` | Primary agent. Plans, splits the request, briefs the workers below, checks their results. |
| [design](agents/design.md) | `openai/gpt-6.3-astra#high` | Architecture, API and data design, UX flows, plans and specs. No code. |
| [dev](agents/dev.md) | `openai/gpt-6.2-sol#high` | Features, bug fixes, debugging, refactors, tests. |
| [audit](agents/audit.md) | `openai/gpt-6.3-astra#high` | Reviews a diff, branch, PR or repo: bugs, security, load, tests, structure, cuts. Read-only. |
| [chores](agents/chores.md) | `openai/gpt-6.1-terra#medium` | Commits, pushes, pulls, merges, conflict resolution, doc rewrites. |
| [web](agents/web.md) | `openai/gpt-6.1-terra#medium` | Searches the web, reads pages, reports findings with links. Changes no files. |
| [writer](agents/writer.md) | `openai/gpt-6.1-terra#medium` | Writes or rewrites texts so they read human, or lists the AI writing tics in a text. |

This branch (`openai`) runs every agent on OpenAI models. `main` runs Claude only; `mixed` uses both providers.

Models follow cost per task times quality: GPT-6.3 Astra where judgment is the product (planning, design, and
reviewing, since a missed bug costs more than the extra tokens); GPT-6.2 Sol at high for the token-heavy work of
writing code; GPT-6.1 Terra at medium for git and doc work, web lookups and prose. The orchestrator runs Astra at
medium: it takes many short routing turns, and OpenAI advises starting Astra low and raising the effort.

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

Models use the `openai` provider: connect it in OpenCode first. If your plan lacks GPT-6.3 Astra, use
`openai/gpt-6.2-astra`. Edit the `model:` line in each file if you use another provider.

## Add an agent

1. Write `agents/<name>.md` (frontmatter + system prompt, see the [agents docs](https://opencode.ai/v2/docs/agents)).
   Its `description` is what the orchestrator routes by: say what it does and its model.
2. Add a row to the table above.
3. Run `./install.ps1`. It adds the agent to the orchestrator's allowed subagents, then installs everything.
