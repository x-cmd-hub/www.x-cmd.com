---
url: /mod/install/cookbook-1.md
---

# x install - Your Cross-Platform Software Installation Swiss Army Knife

In the command-line world, installing software is a common task. But have you ever been frustrated by finding and executing the correct installation commands on different operating systems (Linux distributions, macOS, Windows/WSL)? `apt`, `yum`, `dnf`, `pacman`, `brew`, `scoop`, `winget`... Different package managers, different command formats, sometimes requiring PPAs or source configuration—all of these can interrupt your workflow.

Now, with `x install`, you can say goodbye to these troubles! Like a Swiss Army knife, it aims to be your unified software installation entry point, helping you quickly find and execute installation commands suitable for your current system.

<Terminal demo="/cookbook/mod/install.en.json" size="large" />

## Interactive Exploration: Your Personal Software Marketplace

When you only have a vague impression of the software you want to install, or want to see what treasures `x install` has in its collection, running the `x install` command directly will open a powerful interactive interface (typically based on `fzf` or similar tools).

```sh
x install
```

![x install](/image/mod/install.1_1.en.webp)

In this interface, you can:

::::ol
:::li Fuzzy Search
Type keywords, and the list will filter in real-time, quickly locating the software you need
:::

:::li Real-time Preview
Select a piece of software, and the preview window on the right will immediately display detailed information about that software, including:
- Software Name
- Official Homepage
- Description
- Primary Language
- **Key Installation Command (cmd)**: `x install` intelligently shows the most suitable installation method and its source based on your current operating system and environment
:::

:::li Select and Execute
After finding the software you want, press Enter, and `x install` will guide you to confirm and execute the selected installation command
:::
::::

This interactive experience is like having a portable, on-demand software marketplace!

## Precision Strike: Get Installation Instructions Directly

If you know exactly which software to install, such as `docker` or `dust`, you can pass the software name directly as an argument to `x install`.

```sh
x install docker
x install dust
```

`x install` will quickly look up information on `docker`, analyze your current system environment (such as whether it's Ubuntu or macOS), and then clearly list the recommended installation commands. If multiple installation methods exist (such as system package managers, official scripts, Snap, etc.), it may provide options for you to choose from. After confirmation, installation can begin.

Whether it's common development tools or niche utility programs, as long as it's in the `x install` database, you can quickly get installation instructions and execute the installation through this method.

## Stay Up-to-Date: Update Your Software Installation Database

The software world changes rapidly, with new versions and installation methods constantly emerging. To ensure the information provided by `x install` remains accurate and effective, you need to regularly update its metadata.

```sh
x install --update
```

::: tip
Running this command, x-cmd will fetch the latest software installation information database from its configured source, ensuring you can find the latest and best installation methods
:::

---

`x install` greatly simplifies the complexity of cross-platform software installation through its concise interaction and intelligent backend logic. Whether you're a command-line novice or a seasoned player, it can save you a lot of time searching for documentation and commands, allowing you to focus on what really matters. Try `x install` now and experience a smoother command-line workflow!
