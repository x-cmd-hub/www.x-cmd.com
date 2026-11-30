---
url: /mod/skill/suggest.md
---
# x skill suggest

Recommend suitable skills based on project context


::: tip Reads project context files → gets enabled skill list →
gets all available skill list → AI recommends matching skills.

Requires the corresponding agent to be installed.
:::


## Usage

```sh
x skill suggest [OPTIONS] [FLAGS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--agent` |  | Specify AI agent type |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--app` | Interactive selection and apply |
| `--print` | Print recommendation list only |
| `--auto` | Automatically apply all recommendations |
| `--fit` | Get current agent configuration file path |
