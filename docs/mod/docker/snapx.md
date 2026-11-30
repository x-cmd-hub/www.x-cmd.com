---
url: /mod/docker/snapx.md
---
# x docker snapx

Interactively enter a specified container and run a command.

## Examples

Start an interactive shell in the container named xal-jq.

```sh
x docker snapx --name xal-jq
```

## Usage

```sh
x docker snapx [OPTIONS] [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | The command to execute inside the container (e.g., sh, bash). |


## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--name`, `-n` |  | Specify the name of the container to enter. |
| `--env`, `-e` |  | Set environment variables to pass into the container, in KEY=VALUE format. |
| `--ws` |  | Specify the workspace path to mount into the container from the host. |
| `--user` |  | Set the user to run the command as inside the container (e.g., root, nobody). |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--pwd` | Set the working directory inside the container. Defaults to current path. |
| `--root`, `-r` | Run the command in the container as root. Equivalent to `--user root`. |
