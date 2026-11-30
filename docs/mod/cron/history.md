---
url: /mod/cron/history.md
---
# x cron history

View execution details for a cron job (shows latest if timestamp omitted)

## Usage

```sh
x cron history [OPTIONS] <#1> <#2>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Job name |
| `#2` | Execution timestamp (unix epoch), omit to show latest |


## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--ns` |  | Specify the namespace (default DEFAULT) |
