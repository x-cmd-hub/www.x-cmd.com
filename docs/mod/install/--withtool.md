---
url: /mod/install/--withtool.md
---
# x install --withtool

Install using a specified package manager


::: tip By default, looks up recorded installation methods. Use --direct to skip and call the package manager directly:
x install --withtool brew bun — look up recorded brew method for bun

x install --withtool brew --direct bun — directly install bun via brew
:::


## Examples

Install vim and bun using brew

```sh
x install --withtool brew vim bun
```

Print brew install commands for vim and bun without executing

```sh
x install --withtool brew --printcmd vim bun
```

Directly install bun via brew (skip recorded methods)

```sh
x install --withtool brew --direct bun
```

## Usage

```sh
x install --withtool [FLAGS] <#1> <#2>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Package manager name (brew, apt, npm, pip, go, cargo, pixi, pkgx, etc.) |
| `#2` | Software name(s) to install |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--direct` | Skip recorded methods and directly use the package manager to install |
| `--printcmd` | Print the install command for the specified tool without executing |
