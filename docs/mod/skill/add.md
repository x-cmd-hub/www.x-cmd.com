---
url: /mod/skill/add.md
---
# x skill add

Add skill to current project (installs to both .agents/skills/ and .claude/skills/ by default)


::: tip By default, installs to both .agents/skills/ and .claude/skills/.
Use --agent to limit installation to a specific agent's directory.
:::

::: tip When adding skills with the clawhub/ prefix, the system automatically selects a data source based on your network environment.
Users in China use the ByteDance/Volcano Engine mirror (cn.clawhub-mirror.com) for improved accessibility;

International users use the OpenCLAW official platform (clawhub.ai).

See: https://cn.clawhub-mirror.com/about or https://clawhub.ai/about
:::


## Examples

Example: add pptx skill (installs to both .agents/skills/ and .claude/skills/ by default)

```sh
x skill add anthropics/pptx
```

Example: add pptx skill for claude-code agent only

```sh
x skill add anthropics/pptx --agent claude
```

Example: add self-improving-agent skill from Clawhub

```sh
x skill add clawhub/self-improving-agent
```

Example: add multiple skills from GitHub repo

```sh
x skill add https://github.com/google-gemini/gemini-skills --skill gemini-api-dev --skill gemini-interactions-api
```

Example: add skill from GitHub, skip cache

```sh
x skill add https://github.com/google-gemini/gemini-skills --no-cache
```

## Usage

```sh
x skill add [OPTIONS] [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Skill source (skills or GitHub URL) |


## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--skill-dir` |  | Specify skills directory |
| `--agent`, `-a` |  | Specify AI agent type (limits install to that agent's directory only) |
| `--skill`, `-s` |  | Specify skill name to add |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--project`, `-p` | Install to project scope |
| `--global`, `-g` | Install to global scope |
| `--no-cache` | Skip cache, force re-download |
