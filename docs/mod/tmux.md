---
url: /mod/tmux.md
---
# x tmux

An enhanced wrapper around tmux that simplifies common workflows. It provides more convenient commands and sensible defaults for creating, managing, and switching sessions, windows, and panes in the terminal.


::: info Extends 'tmux' options.
See `tmux --help` for more information.
:::

::: tip
No args or `:session` both go through quickenter — auto-creates if missing, attaches if exists.
:::


## Usage

```sh
x tmux [FLAGS] [SUB_COMMAND]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--setup` | Initialize x-cmd tmux config (run once on first use) |
| `--clear` | Remove the x-cmd bootstrap line from ~/.tmux.conf |
| `--man` | Show the tmux manual |
| `--runmain` | Pass remaining args straight through to system tmux |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x tmux :](/mod/tmux/:.md) | quick enter tmux session (e.g `:<session>`) |
| [x tmux load](/mod/tmux/load.md) | Load tmux layout from a JSON/YAML config file (default: ws.{yml,json} / tmux.{yml,json}) |
| [x tmux theme](/mod/tmux/theme.md) | Manage tmux themes (ls / use / unuse / current / --app) |
| [x tmux msg](/mod/tmux/msg.md) | Shortcut for native tmux's display-message |
| [x tmux pop](/mod/tmux/pop.md) | Shortcut for native tmux's display-popup |
| [x tmux src](/mod/tmux/src.md) | Shortcut for native tmux's source-file |
| [x tmux prompt](/mod/tmux/prompt.md) | Shortcut for native tmux's command-prompt |
| [x tmux confirm](/mod/tmux/confirm.md) | Shortcut for native tmux's confirm-before |
