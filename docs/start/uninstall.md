---
url: /start/uninstall.md
---

# Uninstalling x-cmd

Given that x-cmd is still in early development, some features may not yet be fully developed. We apologize for any inconvenience caused. To facilitate users in restoring their system environment, the uninstallation method is placed in a prominent position.

## Uninstallation Principles

x-cmd aims to be green and portable, so the uninstallation process is very simple. x-cmd's modifications to user directory files are limited to the following two aspects:

1. x-cmd downloads all code and runtime files to the `$HOME/.x-cmd.root` directory
2. To automatically load x-cmd when starting bash and zsh, loading code is added to `.bashrc` and `.zshrc` files: `[ ! -f "$HOME/.x-cmd.root/X" ] || . "$HOME/.x-cmd.root/X"`

## Uninstallation Methods

::::ol
:::li Manual Uninstallation

Based on the principles above, the uninstallation steps are as follows:

1. **Remove loading code:** In `.bashrc` and `.zshrc` files (or the corresponding shell's startup configuration file), find the lines containing `.x-cmd` and delete them
2. **(Optional) Delete x-cmd folder:** If you want to completely remove x-cmd's code, data, and packages, delete the `$HOME/.x-cmd.root` directory
:::
:::li Uninstall using command

1. **Clear auto-loading:** Execute the `x boot clear` command to remove the code that auto-loads x-cmd from the startup configuration file
2. **(Optional) Delete x-cmd folder:** Manually delete the `$HOME/.x-cmd.root` directory: `rm -rf ~/.x-cmd.root`
:::
::::

## Notes

:::warning Deleting `$HOME/.x-cmd.root` may cause running x-cmd instances to malfunction
Deleting this directory may cause running x-cmd instances to malfunction because they rely on code, configuration, or temporary files in that directory.

Recommendations:
1. **Close all x-cmd related shell processes before deleting**
2. **Prioritize removing loading code:** If you do not wish to immediately delete the `$HOME/.x-cmd.root` directory (e.g., concerned about disk space usage), it is recommended to only delete the loading code. Wait until all related shell processes are confirmed to be closed (e.g., after restarting the system) before deleting the directory

The `$HOME/.x-cmd.root` directory usually only contains decompressed code and configuration files, occupying limited space; but it also contains binary files and caches, which may occupy more disk space.
:::

## FAQ

:::details Why don't we provide an x-cmd process detection mechanism? {open}
Currently, any scheme to detect whether x-cmd is running in other shells brings some unacceptable side effects:

1. **Requires a background process to remain in memory**
2. **Requires writing files, which may cause file residue** — If the shell exits abnormally, the cleanup function may not execute, leaving residual files
3. **Increases startup time**

A background process solution may be considered after v6.0.0, with detailed explanation to be provided at that time.
:::
