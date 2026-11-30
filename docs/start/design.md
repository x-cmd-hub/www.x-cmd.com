---
url: /start/design.md
---

# X-CMD Design Overview

X-CMD is a modular command-line toolset developed with **POSIX Shell** and **AWK**, optimized for cloud-era requirements.
It includes a [package manager](/pkg/.md) that requires no root privileges, enabling on-demand download and integration of open-source binary tools to extend functionality and improve performance.

X-CMD's design goal: **Enhance command-line capabilities rather than completely replace existing tools**, achieving extensibility through flexible modularity.


## Core Functionality Enhancements


::::ul
:::li Enhanced Traditional Commands
Wrapped extensions for common POSIX commands:
- [`x uname`](/mod/uname.md) - Beautified output for improved readability
- [`x cd`](/mod/cd.md) - [cd module](/mod/cd.md), enhanced directory switching with quick jump support
:::
:::li On-Demand Tool Download
Built-in package manager integrates common scenarios:
- [`x jq`](/mod/jq.md) - Provides interactive JSON processing combined with [fzf](/pkg/fzf.md)
:::
:::li Cloud Services and AI Access
Cloud service access implemented via `curl` wrapping:
- [`x gh`](/mod/gh.md) - [gh module](/mod/gh.md), GitHub management with friendly UI
- [`x gl`](/mod/gl.md), [`x gt`](/mod/gt.md), [`x cb`](/mod/cb.md) - [gl module](/mod/gl.md), [gt module](/mod/gt.md), [cb module](/mod/cb.md) for GitLab, Gitee, Codeberg
- [`x tldr`](/mod/tldr.md) - [tldr module](/mod/tldr.md), quick command example queries
- [`x openai`](/mod/openai.md), [`x gemini`](/mod/gemini.md) - [openai module](/mod/openai.md), [gemini module](/mod/gemini.md) for LLM access
:::
::::


## Case Study: tping Module

The [tping module](/mod/tping.md) is a typical example of X-CMD's design philosophy.

### Module Structure
`tping` consists of three parts:
1. **Data Collection (run)**: Uses `curl` to obtain Telnet connection data, handles errors, and supports alternative downloads.
2. **Data Parsing (parse)**: Uses AWK to process data, unify formats, and ensure cross-platform compatibility.
3. **Data Visualization (vis)**: Supports CSV, TSV, JSON, heatmaps, bar charts, and other formats for user analysis.

Detailed implementation: [tping source code](https://github.com/x-cmd/x-cmd/tree/main/mod/tping).

### Is POSIX SHELL inefficient? Why use shell/awk? Why not develop with Rust/Go?

Many question shell/awk efficiency, but for tools like `tping`, performance bottlenecks mainly lie in network connection establishment speed, not data processing. The data volume processed by awk is usually small, and its performance overhead is negligible on modern computers.

Compared to compiled languages, shell/awk has other advantages:

- Binary files are limited by instruction set architecture and system dependencies, requiring distribution for different systems/instruction sets/dependency libraries, while shell/awk code runs on almost all systems.
- On target deployment platforms, text code is more transparent than executable binaries, making it easier for users to understand, easier to detect tampering, and easier to modify parameters or even adjust behavior by modifying code on the fly.

#### Why not use JS/TS/Python and other scripting languages

- **Low pre-installation rate:** shell/awk usually comes with the operating system, while JavaScript/TypeScript/Python require additional installation.
- **Long startup time:** The runtime environments of these three have longer startup times than shell/awk, which may become bottlenecks in scenarios requiring quick response.
- **Compatibility issues:** Python and JavaScript runtimes have poor compatibility on musl-based Linux.
- **Text processing efficiency:** awk is highly efficient at text processing.


## Multi-Language Strategy

X-CMD's core is Shell/AWK, but it is not limited to this.
For different scenarios, X-CMD chooses the most suitable implementation language:
- Binary tools: Downloaded and run via [pkg](/pkg/.md).
- Complex scenarios: HTML cleaning uses Deno (TypeScript) to ensure correctness and efficiency.
- Module development: Combines Shell/AWK with other languages, balancing performance and maintainability.

### Example
`x html clean` uses Deno because:
- Regex processing has limitations.
- HTML data volumes are large and require efficient processing.
- Deno provides better runtime security.


## X-CMD as a Shell Tool Library: Providing Missing Features for Modern SHELL Scripts

X-CMD is also a modern Shell tool library, providing:
- JSON/YAML parsing capabilities.
- Terminal UI components.
- Consistent command invocation interface.

> Note: Before v1, interface stability is not guaranteed. It is recommended to focus on module usage rather than direct library interface dependency.


## Design Principles

X-CMD module design follows three principles:

::::ul
:::li UI-Oriented
Enhanced command interaction experience, such as [`ps`](/mod/ps.md), [`docker`](/mod/docker.md)
:::
:::li AI-Oriented
Integrated LLM providing intelligent interaction, see [AI-LLM](/start/ai-llm.md)
:::
:::li Continuous Exploration
Continuously optimizing commands and modules
:::
::::


## Core Components

### Lightweight Package Manager [pkg](/pkg/.md)
Supports installation of:
- Common CLI tools (jq, busybox, ffmpeg, etc.)
- Modern CLI (yq, exa, bat, etc.)
- Various runtimes (python, node, java, etc.)
- Various applications and tools

Approximately 570 tools have been collected and are continuously updated. Fully considering the network environment in China, all resources are hosted in both China and international regions to ensure consistent user experience.

### Cloud Services and AI CLI

::::ul
:::li Git Platform CLI
- [`gh`](/mod/gh.md) - GitHub CLI, smaller and more powerful than the official Go version
- [`gt`](/mod/gt.md) - Gitee support
- [`gl`](/mod/gl.md), [`cb`](/mod/cb.md) - GitLab, Codeberg (completed, pending testing release)
:::
:::li AI Modules
- [`openai`](/mod/openai.md), [`gemini`](/mod/gemini.md) - LLM access
- [`txt`](/mod/txt.md), [`tran`](/mod/tran.md), [`co`](/mod/co.md) - Command line process integration
:::
:::li Public Cloud API CLI
Under development, requires extensive testing before release
:::
::::


### Common Command Enhancements

- [`x git`](/mod/git.md), [`x githook`](/mod/githook.md), [`x gitconfig`](/mod/gitconfig.md)
- [`x cd`](/mod/cd.md) - [cd module](/mod/cd.md), similar to `autojump`, `z`, but written in shell/awk

### Other Modules

- [`x theme`](/mod/theme.md) - [theme module](/mod/theme.md), lightweight theme manager supporting bash/dash/ash/zsh
- [`x hub`](/mod/hub.md) - [hub module](/mod/hub.md), script publishing and deployment platform (coming soon)
- [`x ws`](/mod/ws.md) - [ws module](/mod/ws.md), project environment management tool combining [env](/mod/env.md)/[pkg](/pkg/.md)


## Enhancement, Not Replacement: Collaboration with Native Commands

X-CMD modules are not designed to completely replace native commands, but to enhance and supplement them. X-CMD focuses on improving the experience of commonly used functions through flexible extension mechanisms, providing more convenient interaction and more powerful functionality.

x-cmd does not attempt to completely replace native commands for the following reasons:

- **Incomplete feature coverage:** Each version update of native commands may introduce incompatibilities. Although x-cmd updates more frequently, it does not (and does not need to) encapsulate all native command functions. x-cmd focuses on improving the experience of commonly used functions (about 20%), rather than pursuing complete functional replication.
- **Cannot fully replace native command stability:** System-level installed native commands usually prioritize stability. x-cmd focuses more on providing more convenient interaction and user experience enhancement, but this does not mean it can fully replace native commands' advantages in stability.

Here, **taking the [docker](/mod/docker.md) module as an example:**

- `x docker` can execute all docker subcommands, but the module mainly focuses on managing common functions like images, containers, networks, and logs.
- For these common scenarios, x-cmd provides shorter aliases (e.g., `img` points to `image`; in interactive environments, `x docker` can be abbreviated as `xd`) and richer visualization enhancements.
- For scripting scenarios, native `docker` commands remain the first choice under equal conditions.

**The value of introducing `x docker`:**

1. **More friendly interactive experience:** x-cmd provides shorter commands, aliases, and visualization enhancements, simplifying common operations.
2. **Alleviating pressure from native command updates:** System-level installed native commands usually update less frequently to ensure stability. x-cmd can update more frequently, providing non-essential user experience enhancements and script optimizations without affecting native command stability.
3. **On-demand download and use of external command enhancements:** x-cmd can leverage shell script advantages to conveniently call external commands to extend its functionality. These features are usually not easily integrated into native commands due to binary size limitations. x-cmd can download corresponding external commands on demand to achieve feature enhancement.

In summary, `x docker` and `docker` are two different tools. Although we place great importance on concept alignment when designing `x docker` and avoid confusion from the same concept with different implementations, we hope users do not view it as a drop-in replacement.

Similarly, the above principles and thinking can be extended to other modules, such as `x git` <sup><code>xg</code></sup> vs `git`, `x lua` vs `lua`

## [Support Us](/start/support-us.md)

- X-CMD is a large and interesting collection of tools following Unix philosophy.
- My goal is to build it into a safe, transparent, and powerful tool collection.
- It started with Bash but took shape in shell/awk, blending seamlessly with modern script ecosystems, open-source binary tools, cloud services, and AI/LLM.
- Based on Unix/POSIX environments, X-CMD will become an essential assistant for open-source free developers, gathering collective wisdom to pave the way for imagination and creativity, opening up infinite possibilities.

Now, we invite everyone to:

- Quick install: `eval "$(curl https://get.x-cmd.com)"`
- More detailed installation info: [start/install](/start/.md)
- Please support us [more](/start/support-us.md) (recommend to friends, star, purchase our Hub services)

Thank you for your support!
