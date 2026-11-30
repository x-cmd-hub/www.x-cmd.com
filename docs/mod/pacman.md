---
url: /mod/pacman.md
---
# x pacman

Enhance the pacman command-line experience with interactive UI, mirror management, and proxy configuration

## Examples

Search for and install software tools using an interactive app.

```sh
x pacman
```

Install fzf.

```sh
x pacman install fzf
```

Update local data and upgrade the system.

```sh
x pacman -Syu
```

Delving into the help documentation of the native pacman command.

```sh
x pacman -- -h
```

## Usage

```sh
x pacman [FLAGS] [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | extends `pacman` subcmd or options |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--runmain`, `--` | Run the pacman command directly. |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x pacman install](/mod/pacman/install.md) | Install software tools (interactive APP is used by default in an interactive environment). |
| [x pacman browse](/mod/pacman/browse.md) | Open the pacman Wiki in a browser |
| [x pacman ls](/mod/pacman/ls.md) | List installed software |
| [x pacman la](/mod/pacman/la.md) | Listed installable software |
| [x pacman proxy](/mod/pacman/proxy.md) | Display or change the current proxy used for pacman |
| [x pacman mirror](/mod/pacman/mirror.md) | Display or change the current mirror used for pacman |
