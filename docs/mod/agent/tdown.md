---
url: /mod/agent/tdown.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> tdown

Tear down setup configuration, remove x-cmd prompts and skill0 symlinks


::: info tdown is short for teardown — it reverses what setup did:
1. Remove x-cmd prompts from ~/.agents/AGENTS.md, ~/CLAUDE.md, ~/.codex/AGENTS.md, ~/.gemini/GEMINI.md, ~/.config/opencode/AGENTS.md
2. Remove skills/skill0 symlinks under ~/.agents, ~/.claude, ~/.codex, ~/.config/opencode, ~/.openclaw
3. Remove empty skills directories

Empty markdown files are kept; unify-generated ~/AGENTS.md and symlinks are not affected.
:::


## Examples

Example: Tear down x-cmd agent configuration

```sh
x agent tdown
```

## Usage

```sh
x agent tdown
```