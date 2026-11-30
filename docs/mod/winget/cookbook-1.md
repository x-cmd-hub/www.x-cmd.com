---
url: /mod/winget/cookbook-1.md
---

# x winget - Efficient Windows Package Manager

## Introduction

The `x winget` module provides an efficient package management solution for developers and system administrators on Windows. It runs in terminals like WSL2 or Git Bash, allowing you to use the `winget` command-line tool to install, update, and uninstall Windows programs without opening PowerShell. `x winget` simplifies the Windows package management workflow, improves efficiency, and lets you focus more on development tasks.

## Key Features

`x winget` provides the following main features:

::::ul
:::li Seamless Integration
Use winget commands directly in WSL2 or Git Bash terminals without switching terminals
:::

:::li Winget Command Integration
Directly invoke winget commands for quick software installation, updates, and uninstallation
:::

:::li Mirror Source Configuration
Built-in mirror source configuration for users in mainland China, with one-click switching to domestic mirrors (such as USTC) to accelerate download speeds
:::

:::li Powerful Auto-Completion
Provides powerful command and parameter auto-completion to enhance user experience
:::

:::li Proxy Configuration
Supports setting proxy servers for use in restricted network environments
:::

:::li Search Functionality
Integrates DuckDuckGo search for finding software information. Provides two search modes:
- `x winget : <keyword>`: Search keywords on learn.microsoft.com and github.com/microsoft/winget-pkgs
- `x winget :: <keyword>`: Use DuckDuckGo and AI module to summarize and filter search results
:::
::::

## Quick Start

### Installing Software

Use the `install` or `add` command to install software:

```bash
x winget install 7zip
```

This installs 7-Zip using `winget`. You can add the `-i` or `--installed` parameter to list installed software, and the `-a` or `--all` parameter to list all available software.

### Managing Mirror Sources

Use the `mirror` command to manage `winget` mirror sources:

- Set USTC mirror source:

```bash
x winget mirror set ustc
```

- List all available mirror sources:

```bash
x winget mirror ls
```

- Show current mirror source:

```bash
x winget mirror current
```

- Unset mirror source:

```bash
x winget mirror unset ustc  # Unset USTC mirror
x winget mirror unset all   # Force reset all mirror sources
```

### Setting Proxy

Use the `proxy` command to set `winget` proxy:

- Set proxy:

```bash
x winget proxy use http://127.0.0.1:8080
```

- Set temporary proxy (only valid for current shell):

```bash
x winget proxy try http://127.0.0.1:8080
```

### Listing Installed Software

Use the `ls` or `list` command to list installed software:

```bash
x winget ls
x winget ls -i # Same as x winget ls --installed
```

Use the `la` command to list all available software:

```bash
x winget la
```

### Using DuckDuckGo Search

Use `:` or `::` commands to search on DuckDuckGo:

- Simple search:

```bash
x winget : 7zip
```

- AI-assisted search:

```bash
x winget :: "winget source"
```

### Executing Native Winget Commands

Use `--` to execute native `winget` commands:

```bash
x winget -- search notepad++
```

## Summary

The `x winget` module provides a simple yet powerful interface for managing Windows packages. With its features, you can more efficiently manage software on your Windows system. For more information, visit [https://x-cmd.com](https://x-cmd.com).
