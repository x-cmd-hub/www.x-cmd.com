---
url: /mod/install/--best.md
---
# x install --best

Automatically select the best installation method based on priority

## Examples

Automatically select the best method to install bun

```sh
x install --best bun
```

Print the best install command for bun without executing

```sh
x install --best --printcmd bun
```

Install bun with brew as priority, falling back to xpkg

```sh
x install --best --priority brew,xpkg bun
```

Batch install using best method

```sh
x install --best bun vim
```

## Usage

```sh
x install --best [OPTIONS] [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Software name(s) to install |


## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `-p`, `--priority` |  | Comma-separated tool priority list (e.g. brew,apt,uv) |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--printcmd`, `--dry-run` | Print the best install command without executing |
