---
url: /mod/install/--run.md
---
# x install --run

Run the installation command to install software (interactive selection by default)

## Examples

Interactively select and run a Git installation command

```sh
x install git
```

Automatically install jq using brew

```sh
x install --auto brew/jq
```

Automatically select the best method to install bun

```sh
x install --auto best/bun
```

## Usage

```sh
x install --run [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Software name, or prefixed format like brew/jq, sys/git, best/bun |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--auto` | Automatically route by prefix (brew/*, apt/*, npm/*, sys/*, best/*, etc.) |
