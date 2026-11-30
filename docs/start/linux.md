---
url: /start/linux.md
---

# Linux and MacOS

🎯 This document describes how to install `x-cmd` on `MacOS` systems and Linux distributions such as `Ubuntu`, `Debian`, `Fedora`, and `Alpine`.

After successful installation, welcome to read the [Getting Started Guide](/start/get-started.md) ~ This guide will help you quickly master x-cmd's core features, including auto-completion, theme customization, module management, and package management.

## Installing in POSIX Shell

If you are using a POSIX-compatible shell (such as `bash`, `zsh`, `ash`, `dash`), you can run the following commands directly to complete installation.

::: code-group

```sh [curl]
eval "$(curl https://get.x-cmd.com)"
```

```sh [wget]
eval "$(wget -O- https://get.x-cmd.com)"
```

:::

## Installing in Non-POSIX Shell

### Recommended Solution

It is recommended to install x-cmd in the system shell (e.g., bash), then activate support for the target Non-POSIX Shell:

```bash
# First install x-cmd
eval "$(curl https://get.x-cmd.com)"

# Activate fish support
x fish --setup

# Reopen fish to reload rc files
fish
```

### Installing Directly in Non-POSIX Shell

```bash
## Install x-cmd
curl https://get.x-cmd.com | sh -i

## Activate x-cmd support for fish shell
~/.x-cmd.root/bin/x-cmd fish --setup
```

### Related Shell Topic Documentation

- [fish](/start/fish.md)
- [elvish](/start/elvish.md)
- [nushell](/start/nushell.md)
- [xonsh](/start/xonsh.md)
- [tcsh](/start/tcsh.md)

## Installing in Linux Container Environment

For `CentOS`, `Fedora`, and Linux distributions with `curl` or `wget` pre-installed, you can use the methods described above directly.

### Special Handling for Minimal Container Environments

Some minimal Linux containers may lack necessary tools:

- `Debian`-based containers (e.g., `Debian`, `Ubuntu`) typically do not include `wget` and `curl` by default
- `Alpine` containers have `wget` built-in, but early versions may not support `https`

Therefore, we provide an installation method based on `docker cp`:

```bash
# Method 1: Run a new container and install x-cmd
x docker run -x -it <container name or id>

# Method 2: Install x-cmd for an existing container
x docker setup <container name or id>
```

- Reference: [docker module](/mod/docker.md)

## Installing via SSH

:::warning
TODO: To be supplemented
:::
