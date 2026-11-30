---
url: /mod/abox/cmd.md
---
# x abox cmd

Execute command in container (non-interactive)


::: tip Executes command in specified container without allocating TTY.
If no command is specified, defaults to bash.

If no container name is specified, uses container named "abox-0" by default.
:::


## Examples

Execute ls -la in mybox container

```sh
x abox cmd -n mybox ls -la
```

Execute apt update as root in default container

```sh
x abox cmd -r apt update
```

## Usage

```sh
x abox cmd [OPTIONS] [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Command to execute |


## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `-n`, `--name` |  | Container name |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `-r`, `--root` | Execute command as root user |
