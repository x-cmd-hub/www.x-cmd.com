---
url: /mod/paru.md
---
# x paru

`x paru` is an enhancement tool for the `paru` AUR helper, designed for Arch Linux users.

It greatly simplifies the process of finding, selecting, and installing packages by integrating `fzf`, a powerful interactive fuzzy search tool.

It encapsulates `paru`'s common functionalities into more intuitive subcommands, such as `ls` (to list installed packages) and `info` (to view detailed package information), thereby providing users with a more efficient and user-friendly package management experience.

## Examples

Using fzf as an interactive UI to select the applications you want to install

```sh
x paru fz
```

View the details of the 'x-cmd' package

```sh
x paru info x-cmd
```

View package list

```sh
x paru ls
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x paru fz](/mod/paru/fz.md) | Using fzf as an interactive UI to select the applications you want to install |
| [x paru ls](/mod/paru/ls.md) | View package list |
| [x paru info](/mod/paru/info.md) | View detailed information about a package |
