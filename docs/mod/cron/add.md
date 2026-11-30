---
url: /mod/cron/add.md
---
# x cron add

Add a cron job


::: tip
Not sure if your cron expression is correct? Test it with x cron match first
:::


## Usage

```sh
x cron add [OPTIONS] [FLAGS] <#1> <#2>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Cron time expression (min hour day month dow) |
| `#2` | Command to execute |


## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--ns` |  | Specify the namespace (default DEFAULT) |
| `--name` |  | Specify the job name (must be unique) |
| `--desc` |  | Job description |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--once` | Run only once, auto-delete after execution |
