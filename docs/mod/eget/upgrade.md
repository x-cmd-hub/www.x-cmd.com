---
url: /mod/eget/upgrade.md
---
# x eget upgrade

Refresh use-installed binaries to their latest release (snap cache means repeated 'use' won't auto-upgrade)


::: tip `x eget use <name>` does NOT auto-check for upgrades — after the first install, repeated calls always hit the snap cache with zero network.
To get the latest release you must explicitly run `x eget upgrade`.

Bare `x eget upgrade` (no args, no --all) errors out to avoid footguns — pass either a name or --all.

`update` is an alias for `upgrade` (eget has no package index, so the two are synonymous).
:::


## Examples

Preview all upgradable binaries (no filesystem changes)

```sh
x eget upgrade --dry-run --all
```

Upgrade every use-tracked binary

```sh
x eget upgrade --all
```

Upgrade only entries matching by binname or owner/repo

```sh
x eget upgrade fzf
```

## Usage

```sh
x eget upgrade [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Name or owner/repo (exact match on binname, otherwise substring match on owner/repo) |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--all` | Upgrade every use-tracked binary |
| `--dry-run` | Print current→latest comparison only; do not download or replace files |
