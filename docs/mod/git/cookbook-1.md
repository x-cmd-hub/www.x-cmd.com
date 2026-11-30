---
url: /mod/git/cookbook-1.md
---

# x git - Git Command Enhancement Tool

As a developer, do you work with Git every day? `x git` adds a series of practical features on top of native Git, making your Git workflow more efficient.

## Quick Start

```sh
x git status          # View status
x git br              # View branches
x git lg              # View commit history
```

## Common Operation Enhancements

Say goodbye to tedious Git operations:

::::ul
:::li `x git undo`
Undo the last operation, whether it's staging or committing, easily rollback
:::

:::li `x git recent`
View recently accessed branches for quick switching
:::

:::li `x git clean`
Clean untracked files with interactive selection support
:::
::::

## Interactive Operations

Interactive selection with fzf:

```sh
x git add -p          # Interactive staging
x git br fz           # Interactive branch selection
x git checkout fz     # Interactive checkout
```

## Commit Templates

Standardize commit messages, starting with templates:

```sh
x git commit          # Commit using template
x git cm "fix: bug"   # Quick commit
```

## Enhanced Logs

View more intuitive commit history:

```sh
x git lg
```

## Alias Reference

| Command | Description |
|---------|-------------|
| `x git st` | status |
| `x git br` | branch |
| `x git co` | checkout |
| `x git lg` | Enhanced log |

::: tip
`x git` is fully compatible with native Git commands. You can freely choose to use enhanced features or native commands.
:::
