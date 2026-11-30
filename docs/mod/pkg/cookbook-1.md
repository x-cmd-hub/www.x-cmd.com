---
url: /mod/pkg/cookbook-1.md
---

# x pkg - Command Line Tool Download and Management

Worried about installing command-line tools? Don't want to use complex package managers? `x pkg` is made for you! 500+ curated tools, no root privileges required, one-click installation and ready to use.

## Quick Start

Install tools with just one line:

```sh
x pkg install jq       # Install jq
x pkg install fzf     # Install fzf
x pkg install bat     # Install bat
```

## Three Usage Modes

`x pkg` provides flexible usage options:

::::ul
:::li Direct Execution
No installation, direct invocation, no environment pollution
```sh
x jq '.foo' data.json
```
:::

:::li Session Usage
Available in current shell session
```sh
x pkg try jq
jq '.foo' data.json
```
:::

:::li Global Installation
Permanently added to PATH, available in all shells
```sh
x pkg use jq
jq '.foo' data.json
```
:::
::::

## Tool Search

Not sure if the tool you need is available? Search first:

```sh
x pkg search json      # Search for JSON-related tools
x pkg search git       # Search for Git-related tools
x pkg ls               # List all available tools
```

## Tool Management

Managing installed tools is equally simple:

```sh
x pkg ls installed     # View installed tools
x pkg rm <tool>        # Uninstall tool
x pkg upgrade          # Upgrade tools
```

## Tool Categories

`x pkg` curates various commonly used tools:

*   **Development Tools**: git, docker, kubectl
*   **Text Processing**: jq, yq, fzf, bat
*   **System Tools**: htop, btop, curl, wget
*   **Network Tools**: httpie, curlie

::: tip
All tools are tested and optimized to ensure stable operation across different platforms. No need to worry about dependency issues!
:::
