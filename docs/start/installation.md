---
url: /start/installation.md
---

# Installation Guide

This guide covers how to install, update, and uninstall x-cmd across various shell environments and operating systems.

x-cmd is a command-line library/toolbox developed with POSIX Shell compatible syntax, designed with flexibility and lightweight operation as primary goals. To minimize system impact, x-cmd core runtime depends only on pre-installed system commands and operates solely within the user directory, so installation and most use cases do not require root privileges.

Differences exist between systems and shells. Thanks to user feedback and support, x-cmd provides solutions for these variations.

After successful installation, welcome to read the [Getting Started Guide](/start/get-started.md) ~ This guide will help you quickly master x-cmd's core features, including auto-completion, theme customization, module management, and package management.

## Using the POSIX Shell Installation Script

The most convenient installation method is using the official x-cmd installation script, hosted at [get.x-cmd.com](https://github.com/x-cmd/get/blob/main/index.html).

This script is written in POSIX Shell compatible syntax. Users can download it using `curl` or `wget` and run it directly under **bash, zsh, dash, ash**.

::::ul
:::li Install using `curl` command
```sh
eval "$(curl https://get.x-cmd.com)"
```
:::

:::li Install using `wget` command
```sh
eval "$(wget -O- https://get.x-cmd.com)"
```
:::
::::

<Terminal
   demo="/start/install-cmd-curl.en.json,/start/install-cmd-wget.en.json"
   btn="curl,wget"
   name="curl,wget"
   desc="curl command installation,wget command installation"
   size="large"
/>

## Installing on Fish, Elvish, Nushell, Xonsh, Tcsh

Since the installation script uses POSIX shell syntax, it cannot run directly in non-POSIX shell environments. Please use the following commands:

::: code-group

```bash [curl]
curl https://get.x-cmd.com | sh
```

```bash [wget]
wget -O- https://get.x-cmd.com | sh
```

:::

After installation, to automatically load x-cmd when the shell starts, use the `x <shell-name> --setup` command to configure:

```bash
~/.x-cmd.root/bin/x-cmd fish --setup
```

Topic documentation:
- [fish](/start/fish.md)
- [elvish](/start/elvish.md)
- [nushell](/start/nushell.md)
- [xonsh](/start/xonsh.md)
- [tcsh](/start/tcsh.md)

## Installing on Windows and PowerShell

We provide the [x-cmd.bat](https://get.x-cmd.com/x-cmd.bat) batch script for download, which triggers installation when double-clicked.

Alternatively, you can invoke it from PowerShell:

```powershell
[System.Text.Encoding]::GetEncoding("utf-8").GetString($(Invoke-WebRequest -Uri "https://get.x-cmd.com/x-cmd.ps1").RawContentStream.ToArray()) | Invoke-Expression
```

- Detailed documentation: [Windows Installation](/start/windows.md), [PowerShell Topic](/start/powershell.md)

## Installing via System Package Manager

### Homebrew (macOS & Linux)

[![Homebrew Version](https://img.shields.io/homebrew/v/x-cmd?logo=homebrew&style=flat&colorA=18181B&colorB=107fbc&label=Homebrew)](https://formulae.brew.sh/formula/x-cmd)

x-cmd is officially part of [Homebrew/homebrew-core](https://github.com/Homebrew/homebrew-core) — Homebrew maintainers ship pre-built bottles for macOS and Linux, no local compilation needed.

::::ol
:::li Run the install command
```sh
brew install x-cmd
```
:::
:::li After successful installation, activate in the current user environment <sup><Link href="/start/system-installation#currently-supported-system-package-managers"><i class="i-carbon:information-filled" /></Link></sup>
```sh
x-cmd
```
:::
::::

### APT (Ubuntu/Debian)

x-cmd has applied to enter the official Debian repositories via [ITP #1099644](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1099644). Special thanks to [Benj. Mako Hill](https://mako.cc/) (Debian Developer) for his time reviewing and providing guidance.

The application is still in progress; current status:

1. Build a policy-compliant `.deb` package and host it where reviewers can access it. This step is done; artifacts are on [GitHub Releases](https://github.com/x-cmd/x-cmd/releases).

2. Stand up an official APT repository with GPG signatures and `Release` metadata. The [`x-cmd/deb`](https://github.com/x-cmd/deb) skeleton is in place; GPG signing is being added.

If you're familiar with the Debian packaging process, feel free to assist with review, testing, or recommending a Sponsor — just reply on [bug 1099644](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1099644). **Thanks to every developer helping x-cmd land in mainstream distributions.**

For details on using and packaging the x-cmd deb package, see [x-cmd.com/deb](https://x-cmd.com/deb/).

#### Official APT Repository (Recommended)

x-cmd ships an official APT repository at [`https://www.x-cmd.com/deb/`](https://github.com/x-cmd/deb). The package is architecture-independent (`Architecture: all`) and automatically covers amd64, arm64, armhf, and i386:

::::ol
:::li Add the repository
```sh
echo "deb [trusted=yes] https://www.x-cmd.com/deb/ stable main" \
  | sudo tee /etc/apt/sources.list.d/x-cmd.list
```
:::
:::li Update and install
```sh
sudo apt update
sudo apt install -y x-cmd
```
:::
::::


#### Direct .deb Download

When adding a repository isn't convenient, download the `.deb` from GitHub Releases:

```sh
curl -LO https://github.com/x-cmd/x-cmd/releases/latest/download/x-cmd_0.10.10_all.deb
sudo apt install ./x-cmd_0.10.10_all.deb
```

After successful installation, activate:

```sh
x-cmd
```

### RPM (Fedora)

x-cmd has applied to enter the official Fedora repositories via [Bugzilla #2351807](https://bugzilla.redhat.com/show_bug.cgi?id=2351807). Special thanks to Artur Frenszek-Iwicki (Fedora packager) for his time reviewing and providing guidance.

The application is still in progress; current status:

1. Build a policy-compliant `.rpm` package, with multiple review iterations. The latest submitted version is v0.10.10.

2. Before official acceptance, current builds are available via Fedora's official [COPR `x-cmd/x-cmd`](https://copr.fedorainfracloud.org/coprs/x-cmd/x-cmd), covering Fedora 44 / CentOS Stream 10 / Fedora rawhide.

If you're familiar with Fedora packaging, feel free to assist with review, or recommend a Sponsor — reply on [bug 2351807](https://bugzilla.redhat.com/show_bug.cgi?id=2351807). **Thanks to every developer helping x-cmd land in mainstream distributions.**

For details on using and packaging the x-cmd RPM package, see [x-cmd.com/rpm](https://x-cmd.com/rpm/).

#### Install via COPR (Recommended)

COPR is Fedora's official third-party build and distribution service, signed automatically by Fedora infrastructure, with no extra trust configuration:

::::ol
:::li Enable the COPR repository
```sh
sudo dnf copr enable x-cmd/x-cmd
```
:::
:::li Install x-cmd
```sh
sudo dnf install x-cmd
```
:::
::::

After successful installation, activate:

```sh
x-cmd
```


### APK (Alpine)

x-cmd has applied to enter the official Alpine repositories via [MR !104548](https://gitlab.alpinelinux.org/alpine/aports/-/merge_requests/104548). Special thanks to [@qaqland](https://gitlab.alpinelinux.org/qaqland) and [@Sertonix](https://gitlab.alpinelinux.org/Sertonix) for their time reviewing and providing guidance.

The application is still in progress; current status:

1. Build a policy-compliant `APKBUILD` and pass CI build checks.

2. Stand up an official apk repository with GPG signatures. The [`x-cmd/apk`](https://github.com/x-cmd/apk) skeleton is in place; signing is being added.

If you're familiar with Alpine packaging, feel free to assist with review, or recommend a Sponsor — reply on [!104548](https://gitlab.alpinelinux.org/alpine/aports/-/merge_requests/104548). **Thanks to every developer helping x-cmd land in mainstream distributions.**

#### Official apk Repository (Recommended)

x-cmd ships an official apk repository at [`https://www.x-cmd.com/apk/`](https://github.com/x-cmd/apk), with a single architecture-independent package:

::::ol
:::li Add the repository
```sh
echo "https://www.x-cmd.com/apk/" | sudo tee -a /etc/apk/repositories
```
:::
:::li Update and install
```sh
sudo apk update
sudo apk add --allow-untrusted x-cmd
```
:::
::::

:::tip
The repository is not GPG-signed yet, so installation requires `--allow-untrusted`; this option can be removed once signing is enabled.
:::

After successful installation, activate:

```sh
x-cmd
```

### AUR (ArchLinux)

[![Arch AUR Version](https://img.shields.io/aur/version/x-cmd?logo=archlinux&style=flat&colorA=18181B&colorB=107fbc&label=AUR)](https://aur.archlinux.org/packages/x-cmd)

x-cmd is currently published in [AUR](https://aur.archlinux.org/packages/x-cmd), maintained directly by the x-cmd team. The long-term goal is to enter the official Arch repositories (installable directly via `pacman`), which requires a Trusted User or Developer willing to sponsor.

Current status:

1. The AUR package is actively maintained, kept in sync with x-cmd releases.

2. The Arch community's signal for whether an AUR package is mature enough to promote to the official repositories boils down to two things: AUR vote count (typically 10+ votes starts attracting TU/Dev attention) and whether a TU/Dev is willing to sponsor. Neither requires writing a review — both can be done casually.

If you've installed x-cmd, feel free to drop a Vote on the [AUR page](https://aur.archlinux.org/packages/x-cmd); if you know any Arch TU or Developer, please consider recommending x-cmd. **Thanks to every developer helping x-cmd land in mainstream distributions.**

::::ol
:::li Run the install command
```sh
sudo yay -S x-cmd
# or
sudo paru -S x-cmd
```
:::
:::li After successful installation, activate in the current user environment <sup><Link href="/start/system-installation#currently-supported-system-package-managers"><i class="i-carbon:information-filled" /></Link></sup>
```sh
x-cmd
```
:::
::::


## Other Installation Methods

::::ul
:::li Docker Container
In minimal Linux container environments without `curl` or `wget` pre-installed, you can use:

```bash
x docker run -x -it <container name or id>
x docker setup <container name or id>
```

- Reference: [Docker Module Documentation](/mod/docker.md)
:::

:::li SSH Remote Installation
Deploy the x-cmd all-in-one installation package to the remote server's user directory via scp, and trigger extraction and automatic configuration.

- Reference: [Air-Gap Installation](/start/airgap.md)
:::
::::

## Other System Package Managers

| Package Manager | Status | Tracking |
|---------|------|------|
| apt | Under review | [Debian](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1099644), [Kali](https://bugs.kali.org/view.php?id=9101) |
| apk | Under review | [Alpine MR !104548](https://gitlab.alpinelinux.org/alpine/aports/-/merge_requests/104548) |
| pacman | Under review | [Arch AUR page](https://aur.archlinux.org/packages/x-cmd) |
| dnf | Under review | [Red Hat Bugzilla #2351807](https://bugzilla.redhat.com/show_bug.cgi?id=2351807) |

## FAQ

### Q: How do I update x-cmd?

Run `x upgrade`:

```bash
x upgrade
```

Or rerun the install script:

```bash
eval "$(curl https://get.x-cmd.com)"
```

The upgrade process does not delete older versions of x-cmd and does not affect other open shell environments. See [Upgrade Documentation](/start/upgrade.md).


### Q: How do I uninstall x-cmd?
Run:

```bash
x uninstall self
```

This removes the `~/.x-cmd.root` directory and clears x-cmd loading commands from shell configuration files (e.g. `~/.bashrc`).

Make sure no active processes are calling x-cmd before uninstalling. See [Uninstall Documentation](/start/uninstall.md).
