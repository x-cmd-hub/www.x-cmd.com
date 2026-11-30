---
url: /mod/termux/cookbook-1.md
---

# Termux - Build a Portable Terminal Environment

Termux is a terminal application running on Android systems with Linux-like environment support. Through it, users can use standard Shell, package managers, programming languages (such as Python, Node.js), version control tools (such as Git), and remote connection tools (such as SSH) on mobile devices.

For developers who need to handle tasks anytime, system administrators, and automation script users, Termux provides a lightweight, flexible mobile platform that doesn't require root privileges.

---

## Use `x termux` to Optimize the Termux Experience

`x termux` is an enhanced command set designed by [x-cmd](https://x-cmd.com) specifically for the Termux environment, committed to simplifying operation processes, improving configuration efficiency, and providing a more friendly and accessible terminal experience for new users.

::: tip
Additionally, x-cmd provides a more concise way to run in Termux environments using m, where m is mapped to x termux by default. This command alias comes from the word "machine", emphasizing that you are using a programmable, remotely controllable terminal machine
:::

---

## Overview of x termux Common Enhanced Features

### Package Management Enhancement: Simplified Installation Process

Termux's built-in pkg command can quickly help users find and install software. x-cmd provides a higher-level wrapper on this basis:

::::ul
:::li Automatic Dependency Installation
When you run a command that is not installed, x-cmd automatically calls pkg install for installation without manually searching for package names
:::

:::li Environment Isolation Strategy
On desktop systems, tools are installed in the user directory without polluting the system environment
:::

:::li Interactive Package Selection Interface
Using the m pkg command, you can achieve package search and selection through fzf, improving user operation experience
:::

:::li Consistent Cross-Platform Behavior
Whether Android, Linux, or macOS, x-cmd maintains consistent calling logic, allowing you to enjoy a unified experience across different platforms
:::
::::

- Use x-cmd to run language environments
```bash
x python  # Automatically install and run Python
x node
```

- fzf visual package management: Using the m pkg command, you can open an interactive interface in the terminal to browse, search, select, and install Termux packages without manually typing commands or memorizing complex package names.
```bash
m pkg
```
![pkg_image](/image/mod/termux_pkg_image.webp)

---

### Quickly Switch Software Source Mirrors

Due to network environment differences, the official Termux software source may have slow access in some regions. At this time, you can use the `termux-change-repo` command to switch to domestic mirrors such as TUNA, USTC, or Alibaba Cloud. x-cmd users can directly use m cr to quickly select and apply mirror sources.
```bash
m cr
```

::: tip
This command provides an interactive interface for mirror selection and automatically backs up, updates, and refreshes source configuration without manual file editing
:::

![cr](/image/mod/termux_cr.webp)

### System Information Viewer (Wrapper Based on `getprop`)

Android's getprop command can be used to view system information. However, due to the large amount of data, it leads to incomplete information display on mobile phones, which is not convenient for users to view.

The pp command provided by x-cmd beautifies and wraps it, combining with fzf to provide interactive filtering capabilities, making it convenient for developers, terminal users, and automation scripts to quickly query key system properties.

1. Use fzf interactive view of system properties
```bash
m pp
```
![m_pp](/image/mod/termux_pp.webp)

2. Advanced usage examples
- Regex filter properties (starting with `sms`)
```bash
m pp ^sms
```
- JSON format output + regex filter
```bash
m pp -j ^gsm
```
- Query specified property value (such as SIM operator)
```bash
m pp get gsm.sim.operator.alpha
```

## Summary: Tool Supplements to Make Termux More Efficient and User-Friendly

With `x termux`, Termux users can get a more friendly and efficient terminal experience on top of native features. Whether simplifying dependency installation or viewing system information interactively, these enhancements are designed to lower the barrier to entry and improve daily usage efficiency.

**Target audiences include:**

- Users who need to quickly configure development/remote environments
- Operations personnel executing daily scripts and connecting to servers on mobile devices
- New users who want to improve the interactive experience and avoid manual configuration

`x termux` doesn't change Termux's underlying structure but serves as a functional enhancement supplement, suitable for most non-root environments, helping you more easily use Android devices as portable terminals.

For more usage and support, please visit [x-cmd.com](https://x-cmd.com).
