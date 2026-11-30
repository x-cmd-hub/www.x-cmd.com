---
url: /start/mod.md
---

# Modules in X-CMD

Each feature in X-CMD is packaged as a <u>module</u> in shell/awk code:

- Modules are loaded **on-demand** except for core modules
- Implemented primarily in POSIX Shell for lightweight operation
- Performance-critical features use shell wrappers around open-source binaries

Invoke modules directly via `x <module-name>`. Common modules also provide direct function calls.

::::ul
:::li Compression & Decompression: zuz module
- `x z` invokes `x zuz z` to compress files based on extension
- `x uz` extracts archives of any format
- [=> zuz docs](/mod/zuz.md)
:::

:::li Enhanced cd: cd module
- An enhanced version of cd similar to autojump and z
- `cd` invokes `x cd` for flexible directory navigation
- Set alias: `alias c='x cd'`
- [=> cd docs](/mod/cd.md)
:::

:::li Theme Switching: theme module
`x theme` to select themes, supports bash/zsh/dash/ash
- [theme module docs](/mod/theme.md)
- [theme quick start](/theme/.md)
:::

:::li Environment Management: env module
Combines nvm + pyenv + sdkman + direnv. Similar functionality to asdf but with different underlying implementation
- [env module docs](/mod/env.md)
:::

:::li Workspace Management: ws module
Provides <sup>workspace</sup> environment management with customizable environment variables and dedicated script modules
- [ws module docs](/mod/ws.md)
:::
::::

## Core Modules: env and pkg

X-CMD provides download, usage, and management for multi-version toolchains:

- **env**: Implements environment management functionality
- **pkg**: User-friendly wrapper module

X-CMD is not a comprehensive package manager. Its core goals:

1. Provide development runtimes for rapid script deployment (no sudo, no manual installation)
2. Provide common tools without requiring sudo privileges
3. Tools are cross-platform for easy cross-platform scripting

- [env](/mod/env.md) module docs
- [pkg list](/pkg/.md)

## Software Usage Patterns

::::ol
:::li Temporary Usage
`x <software-name>` downloads and executes on demand, **non-installation mode**
- Software can only be invoked via `x <software-name>`
- Quick and doesn't pollute the user environment
:::

:::li Current Environment Install
`x env try jq` installs jq in the current environment
- Can be invoked directly with `jq`
- Modifies current shell environment variables without affecting other shells
:::

:::li Global Install
`x env use jq` for global installation
- Binaries added to x-cmd's bin directory
- Automatically added to `$PATH`, available in all shells
:::
::::

::: warning Environment Variable Exceptions
Some software requires additional environment variables after installation, such as older Java versions needing `JAVA_HOME`.

- Environment variables are loaded only in current shell and newly started shells
- Other shells need restart or use `x env boot java`
:::

## More Modules

[=> Module list](/mod/.md) contains commonly used stable modules. Unlisted modules are also available but documentation is pending and features may change.

## FAQ

:::details When will modules under development be released? {open}

Approximately 200 modules are currently in development. Due to limited resources, only essential modules are published.
:::

:::details How can I support x-cmd's work? {open}

- [x-cmd hub](https://hub.x-cmd.com) / [hub quick start](/start/hub.md)
- [x-cmd sponsorship program](/support.md)
:::
