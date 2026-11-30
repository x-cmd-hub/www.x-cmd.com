---
url: /mod/install.md
---
# x install

Cross-platform installer — query and install software and skills, with interactive selection, CI/CD auto best-match, or structured output for AI agents


::: tip x i is shorthand for x install — identical in every way.
x i bun is the same as x install bun.
:::

::: tip Recommended exploration path:
1. x install --ls — list all recorded software (supports --tsv output)
2. x install — no arguments opens interactive fzf UI to browse all software and skills
3. x install &lt;name&gt; — lists all install methods for the software, pick interactively
4. x install &lt;prefix&gt;/&lt;name&gt; — skip selection with prefix (e.g. brew/jq, best/bun)
:::

::: tip Prefix format: package_manager/software
brew/jq, apt/git, npm/express, pip/httpie, cargo/ripgrep

sys/bun — system package manager

best/jq — auto-select best method

skill/anthropics/pptx — general skill

clawhub/skill-vetter — clawhub.ai platform skill
:::

::: tip Non-interactive install (CI, scripts) with --best, --sys, --withtool:
x install --best bun — auto-select by priority

x install --sys bun — use system package manager

x install --withtool brew bun — use specified package manager

x install --best --priority brew,apt bun — custom priority

All three support batch install and --printcmd (print without executing):

x install --best --printcmd bun vim
:::

::: tip Install skills with skill/ or clawhub/ prefix:
x install skill/anthropics/pptx

x install clawhub/skill-vetter

Skills go to the global environment by default. For version control or project isolation, use x skill: https://x-cmd.com/mod/skill
:::

::: tip AI Agent (Claude Code, OpenClaw, etc.) workflow:
1. x install --search &lt;keyword&gt; — aggregate search across apt, brew, npm, skills.sh, clawhub.ai
2. x install --printinfo &lt;software&gt; — view details and all install methods
3. x install --best --printcmd &lt;software&gt; — preview install command, then execute

Output supports --json, --tsv, --csv.
:::

::: tip AI Agent (Claude Code, OpenClaw, etc.) environment probing:
x install —env — get platform, architecture, distro info

x install --available-tool — list all supported package managers

x install --available-tool --installed — show only installed package managers

Both support --json, --tsv, --csv output.
:::


## Examples

Open interactive UI to search, browse, and install software and skills

```sh
x install
```

Interactively select and install bun and vim

```sh
x install bun vim
```

Install skills from skill/* or clawhub/* format

```sh
x install skill/anthropics/pptx clawhub/skill-vetter
```

Automatically select the best method to install bun

```sh
x install --best bun
```

Install bun with brew as priority, falling back to xpkg

```sh
x install --best --priority brew,xpkg bun
```

Install vim and bun using brew

```sh
x install --withtool brew vim bun
```

Preview the best install command for bun without executing

```sh
x install --best --printcmd bun
```

Preview brew install command for bun without executing

```sh
x install --withtool brew --printcmd bun
```

Print detailed information and all installation methods for bun

```sh
x install --printinfo bun
```

Output bun info in JSON format for AI agents

```sh
x install --printinfo --json bun
```

Render the latest project card (popularity, recent activity, scorecard) for jq

```sh
x install --report jq
```

Show install methods and the project card together for jq

```sh
x install --info jq
```

Search for software and skills across multiple sources

```sh
x install --search ppt
```

Print current system environment info

```sh
x install --env
```

List all software recorded in the install module

```sh
x install --ls
```

List all package managers supported in current environment

```sh
x install --available-tool
```

Update the resource files of x install

```sh
x install --update
```
## introduce



install is a module used to help users quickly install various software. It can help you quickly find the software installation command suitable for the current system and run the installation command to install the software.

This module is designed to simplify the query process of software installation commands, so that you do not have to search for software installation commands in complicated web pages, and reduce the need to switch back and forth between the browser and the development environment, so that you can focus more on development.



## main feature


1. **Simple and clear**: Directly give the installation command and source of the software without adding other redundant information.
2. **Fast**: The installation command is retrieved from the scheduled install resource package rather than through the network. Therefore, you are not limited by network speed.
3. **Comprehensive**: For specified software, as many installation methods as possible will be given to meet different application scenarios as much as possible. At the same time, the install resource package will also be regularly maintained and updated.

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x install --ls](/mod/install/--ls.md) | List all software supported by the install module |
| [x install --report](/mod/install/--report.md) | Render the latest project card snapshot (popularity, recent activity, scorecard) for a software |
| [x install --info](/mod/install/--info.md) | Print the install recipe and project card together for a software |
| [x install --fzf](/mod/install/--fzf.md) | Enable the interactive fzf UI for the install module |
| [x install --printinfo](/mod/install/--printinfo.md) | Print detailed information and all installation methods for a software (without executing) |
| [x install --printcmd](/mod/install/--printcmd.md) | Print only the installation commands for a software (without executing) |
| [x install --available-tool](/mod/install/--available-tool.md) | Query available package managers in current environment |
| [x install --run](/mod/install/--run.md) | Run the installation command to install software (interactive selection by default) |
| [x install --best](/mod/install/--best.md) | Automatically select the best installation method based on priority |
| [x install --sys](/mod/install/--sys.md) | Install using the system package manager (brew, apt, dnf, apk, etc.) |
| [x install --withtool](/mod/install/--withtool.md) | Install using a specified package manager |
| [x install --search](/mod/install/--search.md) | [EXPERIMENTAL] Search for software and skills across multiple package sources and skill platforms |
| [x install --env](/mod/install/--env.md) | Print current system environment information |
| [x install --update](/mod/install/--update.md) | Update index information |
