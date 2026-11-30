---
url: /start/tcsh.md
---

<h1 class="visually-hidden">tcsh</h1>

## Overview

tcsh is a C shell with programmable command line completion, command line editing, and other features. The x-cmd toolkit integrates with tcsh to enhance its functionality and user experience.

## Installing x-cmd

::::ol
:::li Using curl
Download and install x-cmd in tcsh using curl:

```sh
curl https://get.x-cmd.com | sh
tcsh
```
:::

:::li Using wget
Download and install x-cmd in tcsh using wget:

```sh
wget -O- https://get.x-cmd.com | sh
tcsh
```
:::

:::li Activating Existing x-cmd Installation
If x-cmd is already installed but commands are not found in tcsh, run the following command to activate:

```sh
sh -c '. "$HOME/.x-cmd.root/X"; x upgrade latest; x tcsh --setup'
tcsh
```
:::
::::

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
