---
url: /mod/agent.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span>

Integrate x-cmd into Claude, Codex, Cursor, Kimi and other AI tools.



Two operation modes:
1. request - Single-shot quick calls for simple Q&A
2. job - Long-term task iteration with auto-planning and execution


::: tip
First-time users should run `x agent setup` for initialization, then `x agent --cfg zero_harness=claude` to set default AI tool
:::

::: tip Quick start:
1. `x agent request "Explain this code"` —— Single Q&A
2. `x agent run "Add unit tests"` —— Auto-iterate to completion
3. `x agent run ./agent.md "Fix the bug"` —— Run with predefined config
:::

::: tip Harness is the AI tool interface. Popular options:
- claude —— Claude Code (most capable, recommended)
- codex —— OpenAI Codex
- codex-ds —— OpenAI Codex + DeepSeek model
- kimi-cli —— Kimi CLI
- gemini-cli —— Google Gemini
- opencode —— Open-source multi-model tool

Full list in `x agent --cfg` hint
:::

::: tip Job data is saved to `~/.x-cmd/data/agent/job/` by default, one directory per task (timestamp-named)
Use `--job-id` to reference the same task across commands, e.g.:



`x agent run --job-id mytask ./agent.md "do it"` then `x agent job status --job-id mytask`
:::

::: tip `tdown` is short for `teardown` — it disassembles the agent setup.
It reverses what `setup` did: removes the x-cmd prompts and skill0 symlinks that `setup` installed.
:::

::: tip claude-code requires 2.1.41+ for `claude auth` subcommand
Upgrade: `x env use claude-code` or `npm install -g @anthropic-ai/claude-code`
:::


## Examples

Example: Initialize and select default AI tool

```sh
x agent init
```

Example: First-time AI tool setup

```sh
x agent setup
```

Example: Set Claude as default tool

```sh
x agent --cfg zero_harness=claude
```

Example: Single AI Q&A

```sh
x agent request "Explain this code"
```

Example: Create and execute long-term task

```sh
x agent run "Add unit tests"
```

Example: Run standardized task with config

```sh
x agent run ./agent.md "Fix the bug"
```

Example: Start interactive AI chat in a workspace

```sh
x agent chat --workspace ./myproject
```

Example: Check task status (YAML format)

```sh
x agent job status --job-id mytask --yml
```

Example: Parse Claude Code session log, extract per-turn cost & efficiency stats

```sh
x agent stat parse claude --session-id <uuid>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x agent init](/mod/agent/init.md) | Initialize agent config, interactively select and set default AI tool |
| [x agent setup](/mod/agent/setup.md) | One-click configure all mainstream AI tools, auto-install x-cmd prompts and skills |
| [x agent tdown](/mod/agent/tdown.md) | Tear down setup configuration, remove x-cmd prompts and skill0 symlinks |
| [x agent unify](/mod/agent/unify.md) | Merge scattered AI tool configs into unified ~/AGENTS.md |
| [x agent request](/mod/agent/request.md) | Single-shot non-interactive AI task — auto-runs commands, edits files, and exits after processing the prompt |
| [x agent chat](/mod/agent/chat.md) | Launch interactive AI chat with session reuse and workspace binding |
| [x agent --cfg](/mod/agent/--cfg.md) | Persistent configuration (written to file, cross-shell sessions) |
| [x agent --cur](/mod/agent/--cur.md) | Temporary configuration (current shell only, not written to file) |
| [x agent run](/mod/agent/run.md) | [Shortcut alias] Equivalent to `x agent job run`, run task with predefined agent config |
| [x agent isready](/mod/agent/isready.md) | Check if agent has completed initialization |
| [x agent job](/mod/agent/job.md) | Manage long-term iterative tasks (create, execute, monitor, stop) |
| [x agent stat](/mod/agent/stat.md) | [Experimental] Extract per-turn cost & efficiency statistics from AI agent session logs |
| [x agent classify](/mod/agent/classify.md) | Classify content into predefined categories with LLM (--category defines candidates, positional `-` reads stdin) |
