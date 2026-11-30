---
url: /mod/abox/cmdi.md
---
# x abox cmdi

Execute command in container (interactive)


::: tip Executes command in specified container interactively with TTY allocated.
If no command is specified, defaults to bash.

If no container name is specified, uses container named "abox-0" by default.
:::


## Examples

Start interactive bash in mybox container

```sh
x abox cmdi -n mybox bash
```

Start interactive bash as root in default container

```sh
x abox cmdi -r bash
```

## Usage

```sh
x abox cmdi [OPTIONS] [FLAGS] <#1>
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
