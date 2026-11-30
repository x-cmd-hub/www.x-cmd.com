---
url: /mod/gh/cookbook-1.md
---

# Basic Usage


::: tip
Why reinvent the wheel? What are the advantages over gh?
:::

1. `x gh` has been used internally for a long time (since 2021), integrating many features.
2. Lighter footprint, integrated into x-cmd's 1MB installation package; only depends on curl.
3. We want more consistent TUI and interaction. We use the same design to complete CLI for gitlab, gitee, codeberg, gitea, and forgejo.

## x-cmd's pkg introduces the gh package

Note that x-cmd also supports users conveniently using the official gh command:

::::ul
::: li Enable the official `gh` package

```bash
x env use gh
```
:::

::: li Try `gh` in the current session

```bash
x env try gh  # Or activate only in current session
```
:::
::::
