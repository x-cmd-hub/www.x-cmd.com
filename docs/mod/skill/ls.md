---
url: /mod/skill/ls.md
---
# x skill ls

List activated skills in current project


::: tip Without --skill-dir, scans project and global directories for all agents
(claude, codex, gemini, and generic). Use --agent to limit scope.
:::


## Usage

```sh
x skill ls [OPTIONS] [FLAGS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--agent` |  | Specify AI agent type |
| `--skill-dir` |  | Specify skills directory |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--id` | Output only skill IDs |
| `--fzapp` | Browse and manage interactively with FZF |
| `--preview` | Display in human-readable format |
| `--tsv` | Output in TSV format |
| `--csv` | Output in CSV format |
