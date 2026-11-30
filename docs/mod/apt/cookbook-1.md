---
url: /mod/apt/cookbook-1.md
---

# x apt - Smarter Debian/Ubuntu Package Management

For those who frequently work on Debian, Ubuntu, or their derivatives (like Kali, Raspberry Pi OS), the `apt` command is certainly familiar. But have you ever felt that native `apt` is somewhat inconvenient when searching for packages, switching to domestic mirrors, or checking for security vulnerabilities? `x apt` was born to solve these pain points! It includes all the functionality of `apt` while providing numerous enhancements to make your package management workflow more efficient and pleasant.

<Terminal demo="/cookbook/mod/apt.1.cn.json" size="large" />

## Feature Highlights

::::ul
:::li Interactive Exploration
Say goodbye to the flood of information from `apt search`. Use the `fzf` or `pick` powered interface to easily find, preview, and select packages.
:::

:::li One-Click Mirror Switch
Built-in support for domestic mirrors (Alibaba, Tsinghua, USTC, etc.). `x apt mirror` lets you switch effortlessly without manually editing `sources.list`.
:::

:::li Security Scanning
Integrated `osv-scanner`. `x apt osv` helps you scan installed packages for known vulnerabilities with one command, protecting your system security.
:::

:::li Smart Proxy
`x apt proxy` makes it easier to configure and manage network proxies for `apt` operations.
:::

:::li Seamless sudo
For operations requiring root privileges (installation, updates, mirror switching), `x apt` intelligently uses `sudo`, no need to manually add it.
:::
::::

## Interactive Exploration: Browse Software Like an App Store

Tired of scrolling through `apt search` results? Just run `x apt` (or `x apt fz`) and try it out!

```sh
x apt
```

This launches an interactive interface based on `fzf` (if your environment supports it). You can:

1.  **Real-time Search:** Type keywords to dynamically filter packages.
2.  **Detailed Preview:** Select a package, and the right panel shows `apt show` information including description, version, dependencies, with syntax highlighting for comfortable reading.
3.  **Quick Actions:** After selecting a package, a menu pops up for you to choose the next step: install, reinstall, view details, or even browse the package's official repository page!

![x apt](/image/mod/apt.1_1.webp)

This interactive approach greatly improves the efficiency of finding and deciding which software to install.

## Say Goodbye to Manual Mirror Switching: Easy Domestic Mirror Switching

In domestic network environments, official `apt` sources may not be ideal. `x apt mirror` makes switching mirror sources easier than ever.

First, see which mirrors are currently supported:

```sh
x apt mirror ls
```

You'll see a list similar to this, containing commonly used domestic mirror sites and their aliases:

```
Code          Url                                  Name
ali           mirrors.aliyun.com                   Alibaba Cloud
tuna          mirrors.tuna.tsinghua.edu.cn         Tsinghua University
bfsu          mirrors.bfsu.edu.cn                  BFSU
ustc          mirrors.ustc.edu.cn                  USTC
tencent       mirrors.tencent.com                  Tencent Cloud
```

Want to switch to Tsinghua's mirror? Just execute:

```sh
x apt mirror set tuna
```

`x apt` automatically backs up your current source configuration, then intelligently modifies `/etc/apt/sources.list` or related files based on your system (Ubuntu/Debian/Kali/Raspberry Pi) and architecture, replacing official sources with Tsinghua (security update sources typically remain official or use specific mirrors). Finally, it automatically runs `apt update` to refresh the package list. The entire process requires no manual file editing, done in one step! To restore your previous configuration, use `x apt mirror unset`.

## System Security Scanning: Prevent Issues Before They Happen

Are there known vulnerabilities in packages installed on your system? `x apt osv` can help you check.

```sh
x apt osv
```

This command invokes the powerful `osv-scanner` tool to scan all packages installed via `dpkg` (i.e., packages managed by `apt`) and compares them against the OSV (Open Source Vulnerability) database, listing any security vulnerabilities found. This is crucial for maintaining the security of servers or development environments.

::: tip
`x apt` greatly enhances the native `apt` experience through these carefully designed features. It preserves all of `apt`'s capabilities (you can still use `x apt update`, `x apt upgrade`, `x apt remove <package>`, etc.), while making you more proficient in Debian/Ubuntu package management through its interactive interface, convenient mirror and proxy management, and security scanning features.
:::

Try `x apt` now and experience smarter, more efficient command-line package management!
