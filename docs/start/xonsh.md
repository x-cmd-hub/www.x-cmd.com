---
url: /start/xonsh.md
---

<h1 class="visually-hidden">Xonsh</h1>

## Overview

xonsh is a Python-powered shell that supports mixing Python and shell commands in the command line. The x-cmd toolkit integrates with xonsh to enhance its functionality and user experience.

## Installing x-cmd

::::ol
:::li Using curl
```sh
curl https://get.x-cmd.com | sh
xonsh
```
:::

:::li Using wget
```sh
wget -O- https://get.x-cmd.com | sh
xonsh
```
:::

:::li Activating Existing x-cmd Installation
If x-cmd is already installed but commands are not found in xonsh:

```sh
sh -c '. "$HOME/.x-cmd.root/X"; x upgrade latest; x onsh --setup'
xonsh
```
:::
::::

## Changes Made by `x onsh --setup` to .xonshrc

When running `x onsh --setup`, a startup line is added to `$HOME/.xonshrc` to enable the [x-cmd xonshrc](https://github.com/x-cmd/x-cmd/blob/main/mod/onsh/lib/rc/xonshrc) module when xonsh starts.

### Activation Code

```
test -e "$HOME/.x-cmd.root/local/data/xonsh/xonshrc" && source "$HOME/.x-cmd.root/local/data/xonsh/xonshrc" # boot up x-cmd.
```

- Ends with the marker comment `# boot up x-cmd.`
- Purpose: Import enhanced functions, add PATH entries
- Strategy: Minimize code deletion from .xonshrc to prevent user configuration loss

:::tip Configuration Recommendation
If you install tools through x-cmd (such as starship, asdf) that require activation or configuration in .xonshrc, add your configuration code **after** the x-cmd activation code.
:::

## FAQ

:::details Support Status {open}
**Supported Systems/Environments:** Linux, MacOS, WSL, Cygwin, MSYS2 (such as Gitbash)

**Tools Provided by x-cmd:**
- [Common command wrappers](/mod/zuz.md): cd, ip, ps, tar, apt, brew, etc., smarter than native commands
- [Lightweight package management](/pkg/.md): Implemented in shell and awk for quickly obtaining common software
- [Practical website CLI](/mod/cht.md): API wrappers for github.com, cht.sh, etc.
- [AI tools](/mod/openai.md): CLI for ChatGPT/Gemini/Jina.ai, etc.

**Note**: The above support is currently in Beta.
:::

:::details Current Issues {open}
1. **@ command invocation issue**

   In xonsh, `@<name>` is interpreted as an annotation. When no arguments are provided (such as `@gemini`), xonsh waits for a decorated function to be passed. You can input `;` to avoid this, e.g., `@gemini ;`.

2. **Pipe issue**

   When attempting to wrap x commands in functions to access xonsh environment variables, handling and detecting pipes becomes problematic. Therefore, the current x command disables environment variables and uses file-based passing instead to ensure pipes work correctly.
:::
