---
url: /mod/uninstall/cookbook-1.md
---

# x uninstall - Your Cross-Platform Software Uninstallation Assistant

In daily command-line work, we often use different package managers (such as `brew`, `apt`, `scoop`, etc.) to install various tools and software. Over time, managing these scattered installations—especially uninstalling them—becomes troublesome. You need to remember which manager was used to install each package and look up the corresponding uninstall command.

The `x uninstall` command was designed to solve this pain point. It provides a unified interface and workflow to help you quickly find and uninstall software installed through various methods, or even uninstall `x-cmd` itself.

## Interactive Uninstallation: One-Stop Software Management

When you forget which package manager installed a particular software, or want to browse what software is currently installed on your system that can be managed by `x-cmd`, simply running `x uninstall` is the most convenient approach.

```sh
x uninstall
```

After executing this command, `x uninstall` launches an interactive application interface. It attempts to list installed software from different package managers (such as Homebrew, APT, Scoop, etc., depending on your system and installations). You can conveniently browse this list, select the software you want to process, and then choose to uninstall it or view more detailed installation information.

![1](/image/mod/uninstall.1_1.webp)

This interactive approach greatly simplifies software management, allowing you to complete uninstall operations without memorizing complex commands—just point and click.

## Precise Uninstallation: Specify Package Manager and Software

If you clearly know which software you want to uninstall and which package manager was used to install it, you can use the `rm` subcommand for quick, precise uninstallation.

For example, to uninstall the `bat` package installed via `brew`:

```sh
x uninstall rm brew bat
```

This command directly invokes `brew`'s uninstall function to remove `bat`. The basic format is:

```
x uninstall rm <package-manager-name> <package-name>
```

::: tip
This method is ideal for use in scripts or when you have a clear target and want to complete the task in one step without entering the interactive interface
:::

## Uninstalling x-cmd: Safe Self-Removal

If you decide to stop using `x-cmd`, `x uninstall` also provides an option to uninstall itself.

```sh
x uninstall self
```

Executing this command guides you through the `x-cmd` uninstallation process. Given that this is a significant operation (it will remove `x-cmd` core files and related configurations), `x uninstall self` typically provides clear prompts and confirmation steps to ensure you understand the consequences and prevent accidental operations.

![2](/image/mod/uninstall.1_2.webp)

::: warning
Uninstalling x-cmd is irreversible. Please proceed with caution.
:::

---

In summary, `x uninstall` provides a powerful and convenient unified entry point for managing and uninstalling command-line software from different sources through its interactive interface. Whether for daily maintenance or precise operations, it helps you get the job done easily.
