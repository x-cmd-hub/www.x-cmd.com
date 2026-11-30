---
url: /start/upgrade.md
---

# Upgrading to the Latest Version

## Quick Start

```bash
x upgrade
```

Or, re-run the installation script:

```bash
eval "$(curl https://get.x-cmd.com)"
```

## Explanation

We only release versions that have passed internal rigorous testing. `latest` always points to the latest stable version, and the installation script automatically downloads and updates.

**Upgrade Methods:**

::::ol
:::li Using the installation script
`eval "$(curl https://get.x-cmd.com)"` — This script supports both first-time installation and upgrades.
:::
:::li Using the `x upgrade` command
This command first checks if a new version exists, and if so, executes method 1.
:::
::::

## Upgrade Does Not Affect Open Shells

To ensure the stability of open shells and the reliability of running POSIX Shell scripts, the upgrade process does not delete existing x-cmd code. Shell environments that have loaded old versions are not affected by new versions.

::::ol
:::li Scenario Example
1. You have an open Shell (Shell-A) that has loaded the version pointed to by `latest` (e.g., v0.1.15)
2. You perform an upgrade operation, and `latest` is updated to v0.2.0
3. After the upgrade:
   - Shell-A continues to use x-cmd v0.1.15
   - Newly opened Shells will use x-cmd v0.2.0
:::
:::li How is the Shell that executed the upgrade command handled?
1. If the Shell that executed the upgrade command has not loaded x-cmd, it will load the latest version after the upgrade
2. If the Shell that executed the upgrade command has already loaded x-cmd, it will not immediately load the latest version after the upgrade. The system will start a new Shell in that Shell and load the latest version of x-cmd
:::
::::

## [x-cmd Runtime Mode](/start/shell.md)

### x-cmd as a POSIX Shell Library

For POSIX Shell, x-cmd is a library rather than an external script or command. Therefore, hot-plugging is very difficult.

Hot-plugging was attempted, but due to frequent environment variable modifications (users also modify environment variables when using the shell), and the need to maintain x-cmd's efficient operation and code simplicity and maintainability, this design was eventually abandoned. Therefore, the design avoids loading different versions of x-cmd in one shell, **ensuring it is loaded only once**.

### For Nushell, Elvish, Tcsh, Xonsh, Powershell

For these shells, x-cmd is more like an external command; currently, there is no locking of the x-cmd version in open non-POSIX shells.

In the future, there are plans to lock the x-cmd version in non-POSIX shell environments to improve environment stability.
