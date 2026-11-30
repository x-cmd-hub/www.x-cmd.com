---
url: /mod/install/--sys.md
---
# x install --sys

Install using the system package manager (brew, apt, dnf, apk, etc.)

## Examples

Install bun using the system package manager

```sh
x install --sys bun
```

Print the system package manager install command for bun

```sh
x install --sys --printcmd bun
```

Directly use system package manager to install bun (skip recorded methods)

```sh
x install --sys --direct bun
```

## Usage

```sh
x install --sys [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Software name to install |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--direct` | Skip recorded methods and directly use the system package manager to install |
| `--printcmd`, `--dry-run` | Print the system package manager install command without executing |
