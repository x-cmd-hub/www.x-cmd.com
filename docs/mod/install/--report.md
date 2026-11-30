---
url: /mod/install/--report.md
---
# x install --report

Render the latest project card snapshot (popularity, recent activity, scorecard) for a software


::: tip Fetches latest.card.yml from x-cmd-install-stat, cached for 1 day so the fzf preview pane never refetches.
This is also what the fzf selection pane shows on the right.
:::


## Examples

Render the latest project card for jq

```sh
x install --report jq
```

Dump the raw card YAML for jq

```sh
x install --report --yml jq
```

## Usage

```sh
x install --report [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Software name to query |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--yml` | Output the raw card YAML instead of the rendered card |
