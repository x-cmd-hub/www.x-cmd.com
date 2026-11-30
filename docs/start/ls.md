---
url: /start/ls.md
---

# ls -- File Browsing

File browsing and management are frequent tasks. Beyond including yazi, eza, lf, and ranger, x-cmd also developed `ls` and `stat` that only depend on shell/awk, plus `ll` based on fzf.

Different tools suit different scenarios—choose based on actual needs.

## x-cmd Modules

::::ul
:::li ls module
- Only depends on shell/awk, no third-party dependencies
- Available with just the 1MB x-cmd core package
- Good for browsing deep directories like Java project source trees
:::

:::li stat module
- Only depends on shell/awk
- View detailed file status
:::

:::li ll module
- Depends on fzf (auto-downloaded)
- Good for searching and locating files in large folders
- Quick navigation with arrow keys
- Preview data using general-purpose tools (jq, yq, bat, etc.)
:::
::::

## pkg Tools

### eza

eza is the successor to exa, written in Rust, supporting multiple browsing modes.

```bash
x eza
```

```bash
x env use eza
eza
```

### yazi

```bash
x yazi
```

A terminal file manager written in Rust.

### lf

```bash
x lf
```

Or

```bash
x env use lf
lf
```

### ranger

A file manager written in Python.

## Flat File Location

- **find**: Traditional search command
- **fd**: More user-friendly find alternative
- **rg**: Recursively search file contents

## Generate Directory Trees

### tree command

```bash
x cosmo tree
```

### eza --tree

```bash
x eza --tree
x eza -T
```

## Summary

Different tools suit different scenarios:

| Scenario | Recommended Tool |
|----------|------------------|
| Lightweight browsing | ls, stat |
| Searching large file sets | ll |
| Modern listing | eza |
| Full file manager | yazi, lf, ranger |
| Directory trees | tree, eza -T |
| File finding | fd, rg |

x-cmd lowers the installation barrier, letting users choose the right tool for their scenario more freely.
