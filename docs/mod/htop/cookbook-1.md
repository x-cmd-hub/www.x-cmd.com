---
url: /mod/htop/cookbook-1.md
---

# x htop - Real-time System Monitoring Tool

## Quick Install and Use htop

htop is a powerful interactive system monitoring tool that can display processes, CPU, memory, disk, and network usage in real-time. The `x htop` module simplifies the installation and usage process of htop, allowing quick startup even in environments without pre-installed htop. It uses `pixi` (a fast package manager, please visit [https://prefix.dev/](https://prefix.dev/) for details or run `x pixi --help`) to automatically complete installation in the background.

### Quick Start

```bash
x htop
```

This launches an interactive process viewing interface, distinguishing different types of processes by color, giving you a clear view of system resource usage.

This automatically installs (if needed) and starts htop, displaying real-time system resource information. You can use htop's built-in commands for navigation and operations, such as sorting processes, viewing process details, etc.

<!-- ![x htop](/image/mod/htop.1.webp) *(Screenshot should be replaced with actual image)* -->

### Directly Pass Parameters to Original Command

`x htop` supports passing parameters directly to the htop command. For example, to view htop's help information:

```bash
x htop -- -h        # This is equivalent to directly running `htop -h` command.
x htop -- -u user   # Only show processes for specified user
```

## Features

*   **Interactive Interface**: Supports mouse and keyboard operations
*   **Color Display**: Intuitively displays CPU and memory usage
*   **Process Tree**: Displays process relationships
*   **Real-time Updates**: Dynamically refreshes data

::: tip
In the htop interface:
- Press `P` to sort by CPU
- Press `M` to sort by memory
- Press `T` to sort by running time
- Press `F5` to toggle process tree view
:::

## Summary

The `x htop` module provides a simple and convenient way to use htop to monitor system resources. With pixi support, it eliminates the tedious steps of manually installing htop and allows users to directly use htop commands and their parameters. This makes `x htop` an efficient and easy-to-use system monitoring tool.
