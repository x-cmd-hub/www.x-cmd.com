---
url: /mod/pixi.md
---
# x pixi

Pixi is a cross-platform, multilingual package manager and workflow tool built on the conda ecosystem. Its official website is https://prefix.dev/

This module first tries to use any available PixiJS installation in the current environment. If none is found, it automatically runs `x pixi --install` to install and activate it.

This module is primarily designed to optimize the user experience of installing and using Pixi, such as using the Codeberg Pixi mirror to improve the download experience for users in China.

Furthermore, it introduces the `la` command for interactive searching and previewing installable Pixi packages, and offers x-cmd style commands like `use` and `unuse` for managing global packages within the current user environment.

## Examples

Install fish shell and jq in the user environment. Equivalent to `pixi global install fish jq`

```sh
x pixi use fish jq
```

List the packages and dependency in the user environment.

```sh
x pixi use ls
```

Use the interactive app to search for all available packages

```sh
x pixi
```

Install the yq command globally using pixi

```sh
x pixi g install yq
```

Activate pixi in the current user environment.

```sh
x pixi --activate
```

Activate pixi in the current user environment.

```sh
x pixi --deactivate
```

Install pixi (Install the latest version by default)

```sh
x pixi --upgrade
```

Install pixi (Install the latest version by default)

```sh
x pixi --install
```
## Introduction



The `x pixi` module is an enhanced tool for pixi commands implemented by the x-cmd team using the posix shell. It optimizes the installation and usage experience of pixi commands as follows:
1. Provide auto-completion functionality for advise. For users in China, we also offer a localized version of advise.
2. For users in China, considering the network issues accessing Github, we use a mirror on Codeberg to help users quickly download and install pixi.
3. Provide document search functionality. Support searching for document content on the pixi.sh website from the command line, so that users can quickly obtain the desired pixi command documentation.
4. Provide the `la` command. In an interactive environment, it uses `fzf` as the interactive framework, helping users quickly find the required software and view software information.



## prefix-dev/pixi



[`pixi`](https://github.com/prefix-dev/pixi) is a package and workflow management tool developed in Rust by the [prefix-dev team](https://github.com/prefix-dev). It can download and install various software tools (such as Python, Git, Vim, jq, etc.) and manage project environments, dependencies, tasks, and more.



Built on the Conda ecosystem, `pixi` is compatible with both Conda and PyPI ecosystems. Compared to Conda, `pixi` is compiled into a single executable file, offering faster dependency resolution and package installation, lower memory usage, and more comprehensive project management capabilities. It is an excellent choice for Conda users seeking a lightweight and efficient solution.

## Usage

```sh
x pixi [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | extends `pixi` subcmd or options |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x pixi unuse](/mod/pixi/unuse.md) | Uninstalling the software package in the user environment. Equivalent to `x pixi use rm`, or `pixi global uninstall`. |
| [x pixi use](/mod/pixi/use.md) | Managing software packages within the user environment.  By default, this is equivalent to running  `x pixi use add <pkg> [pkg...]` or `pixi global install <pkg> [pkg...]`. |
| [x pixi --install](/mod/pixi/--install.md) | Install the specified version of pixi |
| [x pixi --uninstall](/mod/pixi/--uninstall.md) | Uninstall pixi and remove related data (the .pixi directory in the HOME directory). |
| [x pixi --activate](/mod/pixi/--activate.md) | Activate pixi, allowing globally installed software to run directly |
| [x pixi --deactivate](/mod/pixi/--deactivate.md) | With pixi deactivated, the newly launched shell won't automatically load pixi's environment variables, like PATH.  This means any software globally installed via pixi will be inaccessible. |
| [x pixi --upgrade](/mod/pixi/--upgrade.md) | Update Pixi to the latest version. |
| [x pixi la](/mod/pixi/la.md) | List the packages supported by pixi |
| [x pixi ddgo](/mod/pixi/ddgo.md) | Search the pixi.sh website for the specified content |
| [x pixi --](/mod/pixi/--.md) | Run the pixi command directly |
