---
url: /mod/pacman/cookbook-1.md
---

# x pacman - Interactive Software Search and Management, One-Click Mirror Switching

## Interactive Software Search Tool

`pacman` is the package manager for Arch Linux and its derivative distributions (such as Manjaro, EndeavourOS, ArcoLinux), used for installing, upgrading, and managing software packages, supporting both binary packages and locally compiled AUR packages (with AUR helpers).

To improve the efficiency of software search and management, `x pacman` provides an `fzf`-based interactive app where users can quickly find and view various software tools and their installation information.

::: tip
If `fzf` is not installed in your environment, when executing the `x pacman` command, `x-cmd` will automatically download and launch `fzf`—no need to pre-install `fzf`
:::

```sh
x pacman
```

![x pacman](/image/mod/pacman.1_1.webp)

![x pacman](/image/mod/pacman.1_2.webp)

In the interactive app, you can use fuzzy search to find software tools:

::::ul
:::li Left Window
Displays the package names of software tools
:::

:::li Right Window
Displays related information about the software tools, such as version, dependencies, etc.
:::

:::li Next Steps
After selecting software and pressing Enter, a next-step quick operation menu will be provided, such as installing or removing software
:::
::::

This interactive approach allows you to efficiently find and manage software packages in your system without memorizing complex pacman commands.

## Quickly Switch pacman Mirrors

pacman uses the system-configured mirror sources by default, but different regional mirrors may vary in speed and stability.

To make downloads faster and more stable, you can use the following command to switch mirror sources. For example, to set the pacman mirror source to Tsinghua University Mirror (TUNA):

```sh
x pacman mirror set tuna
```

![x pacman](/image/mod/pacman.1_3.webp)

After running the above command, `x pacman` will automatically update the `/etc/pacman.d/mirrorlist` configuration file and **refresh the package database**.

Additionally, `x pacman` supports setting multiple mirror sources including Alibaba Cloud, University of Science and Technology of China (USTC), etc. You can run the `x pacman mirror ls` command to view all available mirror sources.

::: tip
Use `x pacman mirror ls` to view all available mirror sources
:::

---
[More] To learn more about the pacman module, please visit x-cmd official website - x-cmd.com/mod/pacman
