---
url: /start/elvish.md
---

<h1 class="visually-hidden">Elvish</h1>

## Overview

Elvish is a modern shell written in Go, suitable for users who want to perform complex data processing and interactive operations in the command line. The x-cmd toolkit integrates with Elvish to enhance its functionality and user experience.

## Installing x-cmd

::::ol
:::li Using curl
```sh
curl https://get.x-cmd.com | sh
elvish
```
:::

:::li Using wget
```sh
wget -O- https://get.x-cmd.com | sh
elvish
```
:::

:::li Activating Existing x-cmd Installation
If x-cmd is already installed but commands are not found in Elvish:

```sh
sh -c '. "$HOME/.x-cmd.root/X"; x upgrade latest; x elv --setup'
elvish
```
:::
::::

:::info Possible Installation Errors
During installation, you may see this error:

```sh
sh: Cannot set tty process group (No such process)
```

This occurs when using `sh -i` with piped commands, as `sh -i` cannot obtain a controlling terminal (tty) for interaction. This is normal shell behavior and does not affect x-cmd installation or operation. It can be safely ignored.
:::

## Changes Made by `x elv --setup` to rc.elv

When running `x elv --setup`, the following operations are performed:

1. Adds two modules [x.elv](https://github.com/x-cmd/x-cmd/blob/main/mod/elv/lib/rc/x.elv) and [a.elv](https://github.com/x-cmd/x-cmd/blob/main/mod/elv/lib/rc/a.elv) to `$HOME/.config/elvish/lib`
2. Adds a line to `$HOME/.config/elvish/rc.elv` to enable these modules at startup

### Activation Code

```sh
use os; if (os:is-regular $E:HOME/.config/elvish/lib/x.elv) { use x; x:init; }     # boot up x-cmd in Elvish.
```

- Code injection is performed by the [elv module code](https://github.com/x-cmd/x-cmd/blob/4564500d90cb213e5c914d1bf05aef48159ce29d/mod/elv/lib/__setup#L57)
- Ends with the marker comment `# boot up x-cmd in Elvish.`
- Purpose: Import enhanced functions, add PATH entries
- Strategy: Minimize code deletion from rc.elv to prevent accidentally removing user configurations

:::tip Configuration Recommendation
If you install tools through x-cmd (such as starship, asdf) that require configuration in `rc.elv`, add your configuration code **after** the x-cmd activation code.
:::

## FAQ

:::details Support Status {open}
1. **Supports pixi installation and automatic activation**

2. **At-prefixed alias support**
   - Aliases starting with @ are mainly used for LLM modules (such as @gpt, @gemini in the chat module, and @zh, @en in the writer module)
   - Since Elvish does not support @-prefixed aliases, writer module aliases are provided as `a:en`, `a:zh` instead
   - Since the `a:` approach is already used for module wrapping, writer activates all language aliases directly (other shells enable based on system language)
   - Currently, aliases cannot be disabled at startup via `x boot alias disable [chat|writer]` in Elvish

**Note**: The above support is currently in Beta.
:::
