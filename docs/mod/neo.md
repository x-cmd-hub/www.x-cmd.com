---
url: /mod/neo.md
---
# x neo

Neofetch is an updated version of screenfetch, where "neo" means "new".

X-CMD interprets it as Neo (from The Matrix). The default subcommand

"fetch" provides functionality similar to neofetch.



In the long term, neo will evolve into an AI agent that assists users

in managing and understanding their OS based on system information.

We will soon provide "x neo chat" for interactive OS assistance.



Currently, it shows OS, kernel, uptime, packages, shell, desktop

environment, window manager, CPU, GPU, memory and other system

information alongside distribution ASCII art logos.

It supports both standard and large ASCII art logos, multiple

display modes (mini/std/all/llm/ui), and customizable info widgets.


::: tip Use 'x neo logo ls' to see all supported distro logos
Use 'x neo logo large &lt;name&gt;' to display large ASCII art

Use 'x neo --cfg' to configure startup behavior
:::


## Examples

Display system info with default settings

```sh
x neo
```

Show all available system information

```sh
x neo fetch --all
```

List all supported distribution logos

```sh
x neo logo ls
```

Print the Arch Linux ASCII art logo

```sh
x neo logo print arch
```

Print the large Arch Linux logo

```sh
x neo logo large arch
```

Show minimal system information

```sh
x neo fetch --mini
```

Display system info without logo

```sh
x neo fetch --no-logo
```

Configure startup behavior

```sh
x neo --cfg
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x neo fetch](/mod/neo/fetch.md) | Display system information (default command) |
| [x neo logo](/mod/neo/logo.md) | Logo operations - print ASCII art logos |
| [x neo update](/mod/neo/update.md) | Update the neo module |
| [x neo boot](/mod/neo/boot.md) | Boot operations for startup display |
| [x neo fastfetch](/mod/neo/fastfetch.md) | Run fastfetch command |
| [x neo --cfg](/mod/neo/--cfg.md) | Configure neo settings (startup, tmux, ssh modes) |
