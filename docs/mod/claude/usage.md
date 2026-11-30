---
url: /mod/claude/usage.md
---
# x claude usage

Analyze token usage and costs

## Examples

Show token usage and costs for the last 7 days

```sh
x claude usage
```

Show token usage and costs from 2025-12-25 to now

```sh
x claude usage daily --start 2025-12-25
```

Show token usage and costs grouped by project

```sh
x claude usage projects
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x claude usage daily](#x-claude-usage-daily) | Daily token usage and costs |
| [x claude usage monthly](#x-claude-usage-monthly) | Monthly token usage and costs |
| [x claude usage projects](#x-claude-usage-projects) | Token usage and costs by project |


### x claude usage daily

Daily token usage and costs


- **Usage**:

```sh
x claude usage daily [OPTIONS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--start` |  | Start date |
| `--end` |  | End date |


### x claude usage monthly

Monthly token usage and costs


- **Usage**:

```sh
x claude usage monthly [OPTIONS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--start` |  | Start month |
| `--end` |  | End month |


### x claude usage projects

Token usage and costs by project


- **Usage**:

```sh
x claude usage projects
```