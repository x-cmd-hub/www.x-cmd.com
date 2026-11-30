---
url: /mod/skill.md
---
# x skill

Manage Agent Skills to enhance LLM task execution.



Skills are reusable capabilities that extend LLM abilities for specific tasks.

This module allows you to browse, add, remove, and manage skills for various AI agents.


::: tip Quick start:
1. Run 'x skill lr' to see all available skills
2. Run 'x skill ls' to see activated skills in current project
3. Run 'x skill suggest' to get AI-recommended skills for your project
:::

::: tip Skill source prefixes:
- clawhub/*        — Clawhub platform
- x-mod/*          — x-cmd built-in module
- &lt;author&gt;/&lt;name&gt;  — awesome list, auto-cached (e.g. anthropics/pptx)
- GitHub URL       — install directly from repo
:::

::: tip x-mod/* represents an x-cmd built-in module.
Use 'x &lt;mod&gt; --help' for documentation.

To keep across sessions, note it in AGENTS.md.
:::

::: tip Agent skill directories (when --agent is specified):
claude → .claude/skills/    gemini → .gemini/skills/

codex  → .codex/skills/     others → .agents/skills/

Without --agent, installs to both .agents/skills/ and .claude/skills/.

Global scope: ~/.&lt;agent&gt;/skills/

Override with --skill-dir.
:::


## Examples

Example: list all available skills

```sh
x skill lr
```

Example: list activated skills in current project

```sh
x skill ls
```

Example: auto-apply AI-recommended skills

```sh
x skill suggest --auto
```

Example: add pptx skill

```sh
x skill add anthropics/pptx
```

Example: add pptx skill for claude-code agent only

```sh
x skill add anthropics/pptx --agent claude
```

Example: add multiple skills from GitHub repo

```sh
x skill add https://github.com/google-gemini/gemini-skills --skill gemini-api-dev --skill gemini-interactions-api
```

Example: remove skill-creator skill from current project

```sh
x skill rm --skill-dir .claude/skills anthropics/skill-creator
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x skill ls-remote](/mod/skill/ls-remote.md) | List all available skills from remote repository |
| [x skill ls](/mod/skill/ls.md) | List activated skills in current project |
| [x skill info](/mod/skill/info.md) | Show index information of specified skill |
| [x skill cat](/mod/skill/cat.md) | Display full content of specified skill |
| [x skill which](/mod/skill/which.md) | Show file path of specified skill |
| [x skill update](/mod/skill/update.md) | Update skill data index |
| [x skill suggest](/mod/skill/suggest.md) | Recommend suitable skills based on project context |
| [x skill dir](/mod/skill/dir.md) | Summarize and list specified skill directories |
| [x skill add](/mod/skill/add.md) | Add skill to current project (installs to both .agents/skills/ and .claude/skills/ by default) |
| [x skill rm](/mod/skill/rm.md) | Remove skill from current project |
