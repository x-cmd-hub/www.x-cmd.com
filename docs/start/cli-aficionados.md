---
url: /start/cli-aficionados.md
---

# About x-cmd

`x-cmd` (pronounced "x command") is a **command-line toolset and library** written in `POSIX shell`, designed to help users accomplish tasks more efficiently and comfortably in the command line.

`x-cmd` organizes code internally as [mod (modules)](/mod/.md), and externally invokes different functional modules through `x <mod>` commands, such as [`x ip`](/mod/ip.md) to call IP information-related functionality.

## Main Modules

::::ul
:::li Optimizing Traditional Command Tools
Wrapping traditional command tools to make them more usable and provide more readable output, such as [`x ping`](/mod/ping.md), [`x cd`](/mod/cd.md), [`x apt`](/mod/apt.md), [`x git`](/mod/git.md)
:::

:::li Package Manager
A [package manager](/pkg/get-started.md) that works without `root` privileges, implemented in `POSIX shell` and `awk`, obtaining and using third-party open source software tools (such as [`node`](/pkg/node.md), [`fzf`](/pkg/fzf.md), [`nvim`](/pkg/nvim.md)) in a lightweight and secure way
:::

:::li Lightweight Script CLI
Integrating common command-line functions, provided in a more lightweight and efficient way, such as [`x theme`](/mod/theme.md), [`x tldr`](/mod/tldr.md), [`x ws`](/mod/ws.md), [`x openai`](/mod/openai.md)
:::
::::

## As a Command-Line Toolset

In command-line interactive scenarios, `x-cmd` is the "Infinity Gauntlet" of the "command-line universe," with modules like individual "Infinity Stones":

::::ul
:::li x theme
Beautify the command line, providing 130+ command-line prompt themes, `symbol` features, `emoji` features, and `transient` functionality

![x theme](/image/start/other-theme.webp)
:::

:::li x advise
Complete partial commands, use `Tab` key to get command completion items and corresponding suggestions

![x advise](/image/start/other-advise.en.webp)
:::

:::li x install / x pkg
Download and install third-party software tools, providing installation methods for 1000 software tools

![x install](/image/start/other-install.en.webp)
:::

:::li AI Modules
`x openai` and other modules have access capabilities to `openai` and other `LLMs`, such as using `ChatGPT` services in the command line

![@gpt](/image/start/other-gpt.en.webp)
:::
::::

## As a Shell Tool Library

`x-cmd` can be used as a `POSIX shell` tool library, providing important but lacking functionality for modern scripting:

- Use `x jq` and `x yq` modules to automatically download `jq`, `yq`, processing json/yml data obtained from Web APIs with minimal environmental impact
- Use interactive Terminal UI components provided by `x ui` module to enhance script interaction experience with minimal dependencies

::: warning Not Recommended as Library Before v1
- **Current development focus is on application modules**. Planning to rapidly accumulate application module practical experience, clarify requirements and design element balance, continuously polish `x-cmd`'s interface and design as a library
- **No forward compatibility guaranteed before v1**. Although we try to maintain forward compatibility for modules already documented as public, ultimately for v1 simplicity and user experience, library interfaces will be continuously streamlined and adjusted
- Still exploring the best library function calling methods on various `POSIX shell`, making balanced adjustments based on performance, current mainstream hardware performance, usage scenarios, and other factors
:::

## x-cmd and Native Commands

For traditional command tools and native commands (such as `ping`), `x-cmd`'s corresponding modules are not replacements but **enhancements**, like Iron Man and Tony:

- `x-cmd` modules focus on improving the user experience of native commands' commonly used features (about 20%), without (and without needing to) encapsulate all native command functionality
- System-installed native commands usually prioritize **stability**; `x-cmd` modules focus more on providing convenient **interaction and user experience**
- For features that native commands aren't convenient to integrate, `x-cmd` can leverage `shell` script advantages to download third-party software tools on demand and extend their functionality

Taking `x docker` module as an example:
- `x docker` command can execute all `docker` subcommands; module enhancements mainly focus on images, containers, networks, and logs and other common functions
- `x docker` provides richer visualization enhancements, such as `x docker ps` viewing and managing `docker` containers through interactive APP in the command line
- Common commands have shorter aliases; for example, `x docker` can be abbreviated as `xd`, `x docker image` can be abbreviated as `xd img`

## Security and Privacy

::::ul
:::li Code Transparency
Implemented in `shell` and `awk`, every line of code can be reviewed and verified
:::

:::li Reliable Package Sources
Packages in the pkg system are confirmed by the `x-cmd` team from official sources, and repackaged to minimize potential security issues
:::

:::li Container Sandbox Priority
Prioritize isolating applications and services in sandbox environments to reduce risk and enhance security
:::

:::li Secure Permission Control
Prioritize technologies with built-in permission control mechanisms like `Deno`, `WASM` to ensure execution environment security
:::

:::li Minimized Data Sharing
Designed services only use and share absolutely necessary information when collecting, transmitting, and processing data. For example, when using MAC address query services, only the first ten digits of the device MAC address are uploaded
:::
::::

## Finally

The `x-cmd` team, guided by `Unix` philosophy, aims to make `x-cmd` a secure, transparent, powerful, and interesting tool collection.

`x-cmd` started with `bash`, took shape with `shawk`, and blends with modern scripting ecosystems, open source binary tools, cloud services, AI/LLM. Based on `Unix/POSIX` environments, `x-cmd` will eventually become the Infinity Gauntlet for open source free developers, gathering collective wisdom in the palm, clearing obstacles for imagination and creativity, and opening up infinite possibilities.

- Quick install: `eval "$(curl https://get.x-cmd.com)"`
- More detailed installation guide: [start/install](/start/.md)
- Looking forward to starring on `Github` or recommending `x-cmd` to friends
