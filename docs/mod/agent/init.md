---
url: /mod/agent/init.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> init

Initialize agent config, interactively select and set default AI tool


::: tip What does `x agent init` do?
It picks and configures your default AI tool (e.g. Claude Code, Codex, Kimi CLI).

You usually run it once; use `x agent --cfg` to view or change the default later.

Note: init is not setup.
- init: choose your default AI tool and verify login / API key.
- setup: install x-cmd prompts and skills into the AI tool directories.

Recommended: run `x agent init` first, then `x agent setup`.

Want to temporarily switch tools without changing defaults? Use `x agent --cur set zero_harness=<tool-name>`.
:::

::: tip Supported AI tools:
- claude / claude-* — Claude Code and provider variants
- codex — OpenAI Codex
- codex-ds — OpenAI Codex + DeepSeek model
- cursor — Cursor Agent
- gemini-cli — Google Gemini
- opencode — Open-source multi-model tool
- kimi-cli — Kimi CLI
:::


## Examples

Example: Initialize config, interactively select default AI tool (minimal mode)

```sh
x agent init
```

Example: Full configuration mode, show all supported AI tools

```sh
x agent init --full
```

## Usage

```sh
x agent init
```