---
url: /start/nushell.md
---

<h1 class="visually-hidden">Nushell</h1>

## Overview

Nushell is a Rust-powered shell providing a modern user interface and powerful data processing capabilities. The x-cmd toolkit integrates with Nushell to enhance its functionality and user experience.

## Installing x-cmd

::::ol
:::li One-Line Installation
Download and install x-cmd in Nushell using curl or wget:

```bash
curl https://get.x-cmd.com | sh
```

or

```bash
wget -O- https://get.x-cmd.com | sh
```
:::

:::li Activating Existing x-cmd Installation
If x-cmd is already installed but commands are not found in Nushell:

```sh
sh -c '. "$HOME/.x-cmd.root/X"; x upgrade latest; x nu --setup'
nu
```
:::
::::

## Theme Customization

While x-cmd's [theme module](/mod/theme.md) only supports POSIX shells, you can easily use ohmyposh and starship themes through x-cmd:

```bash
x starship
```

```bash
x ohmyposh
```

x-cmd provides dedicated [starship](/mod/starship.md) and [ohmyposh](/mod/ohmyposh.md) modules with automatic installation, configuration, and theme preview features. Unified theme control commands let you easily set your preferred theme.

## How `x nu --setup` Works

When running `x nu --setup`, a startup line is added to `$HOME/.config/nushell/env.nu`:

```
const ___X_CMD_ROOT = '$HOME/.x-cmd.root'; source $"($___X_CMD_ROOT)/local/data/nu/rc.nu"; # boot up x-cmd
```

This line:
- Imports enhanced functions
- Adds PATH entries
- Includes the marker comment `# boot up x-cmd.` at the end

:::tip Configuration Recommendation
If you install tools through x-cmd (such as starship, asdf) that require activation or configuration in env.nu, add your configuration code **after** the x-cmd activation code.
:::

## FAQ

:::details Support Status {open}
1. **Supports pixi installation and automatic activation**

2. **@-prefixed alias support**
   - Aliases starting with @ are mainly used for LLM modules (such as @gpt, @gemini, @o in the chat module, and @zh, @en in the writer module)
   - Since Nushell does not support @-prefixed aliases, writer module aliases are provided as `a:en`, `a:zh` instead
   - Currently, aliases cannot be disabled at startup via `x boot alias disable [c|xx|xw|xd|xg|xp|co|coco|chat|writer]` in Nushell

**Note**: The above support is currently in Beta.
:::

:::details Current Issues {open}
**Pipe issue**: When attempting to wrap x commands in functions to access Nushell environment variables, handling and detecting pipes becomes problematic. Therefore, the current x command disables environment variables and uses file-based passing instead to ensure pipes work correctly.
:::
