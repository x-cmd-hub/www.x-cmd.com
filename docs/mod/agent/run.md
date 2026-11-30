---
url: /mod/agent/run.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> run

[Shortcut alias] Equivalent to `x agent job run`, run task with predefined agent config


::: tip
Shortcut alias: `x agent run` is a shortcut for `x agent job run`, fully equivalent
:::

::: tip run vs exec:
- run: Requires agent.md config, good for standardized reusable workflows
- exec: Direct description, good for one-off exploratory tasks

run supports all exec parameters (--harness, --max-iterations, etc.)
:::

::: tip Example agent.md format:
```
# Role
You are a senior frontend developer.

# Rules
- Use TypeScript
- Follow React best practices
```

Supported files: GOAL.md, AGENTS.md, AGENT.md, agent.md, SKILL.md, skill.md, CLAUDE.md, CODEX.md, GEMINI.md
:::

::: tip Common parameter combinations:
--yolo: Auto-confirm dangerous operations (e.g. file deletion)

--skill: Load extra skills, e.g. `x agent run --skill python --skill docker ./agent.md "deploy"`

--goal: Override task goal from config file

--prompt: Append system prompt
:::


## Examples

Example: Execute standardized task with agent.md config

```sh
x agent run ./agent.md "Implement OAuth2 login"
```

Example: Yolo mode auto-deploy (skip dangerous op confirmations)

```sh
x agent run --yolo ./deployment-agent/ "Deploy to production"
```

Example: Specified job-id + skills, easy to track status later

```sh
x agent run --job-id auth-refactor --skill python ./backend-agent/ "Refactor auth"
```

Example: Limit iterations + debug mode, quickly locate issues

```sh
x agent run --max-iterations 10 --debug ./test-agent/ "Fix failing tests"
```

Example: Specific harness + continuous session for long tasks

```sh
x agent run --harness claude --continuous ./chat-agent/ "Implement chat feature"
```

## Usage

```sh
x agent run [OPTIONS] [FLAGS] <#1> <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Agent config file or directory path |
| `#n` | Additional arguments/Description text |


## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--skill` |  | Load additional skills (can be used multiple times) |
| `--job-dir` |  | Parent directory for job records |
| `--job-id` |  | Job ID (auto-generated as timestamp, e.g. 260527_193035) |
| `--goal` |  | Override task goal description |
| `--prompt` |  | Append system prompt |
| `--exp` |  | Inject historical experience and lessons (influences AI decisions) |
| `--harness` |  | Specify AI tool interface |
| `--max-iterations` |  | Maximum iterations (prevents infinite loops, default 100) |
| `--inrow` |  | Consecutive no-progress threshold to stop (default 2) |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--continuous` | Continuous session mode (all iterations share one session, preserving full context) |
| `--debug` | Output debug logs, view internal requests for each iteration |
