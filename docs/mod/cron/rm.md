---
url: /mod/cron/rm.md
---
# x cron rm

Remove a job by name


::: tip
Want to confirm before deleting? Check with x cron ls first
:::


## Usage

```sh
x cron rm [OPTIONS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Job name (legacy positional, prefer --name) |


## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--ns` |  | Specify the namespace (default DEFAULT) |
| `--name` |  | Job name |
