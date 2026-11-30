---
url: /mod/abox/tmux.md
---
# x abox tmux

Connect to container via tmux


::: tip Starts a tmux session in the container, suitable for long-running interactive tasks.
If no container name is specified, connects to container named "abox-0" by default.
:::


## Examples

Connect to default container via tmux

```sh
x abox tmux
```

Connect to container named mybox via tmux (short form)

```sh
x abox t mybox
```

Connect to container named mybox via tmux and start a tmux session named claude

```sh
x abox t mybox:claude
```

## Usage

```sh
x abox tmux|t <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Container name (optional, defaults to abox-0) |
