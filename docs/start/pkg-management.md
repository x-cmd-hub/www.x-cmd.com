---
url: /start/pkg-management.md
---

# X-CMD PKG Introduction and Comparison

In addition to fully leveraging the powerful capabilities of POSIX Shell, AWK, and a series of Unix pre-installed tools, X-CMD modules use numerous powerful external tools (such as jq, yq, jj, fzf, etc.).

We aim to directly solve the download and installation of these external tool dependencies in a secure, minimal environmental impact way; rather than leaving these dependency installations to users, and certainly not wanting to trouble root users.

During the recent three years of development, multiple mainstream solutions have been researched. The following comparisons are not meant to conclude superiority or inferiority, but only to introduce pkg's design philosophy and applicable scenarios.

## Characteristics/Design Philosophy of [`x pkg`](/pkg/.md)

<!-- > [pkg Metadata Introduction](/pkg/meta.md) · [pkg Software Sources](/pkg/source.md) · [pkg Implementation Details](/pkg/impl.md) -->

::::ul
:::li Cross-Platform Support
Available on Windows, Linux, MacOS (BSD-like system support to be added later)
:::

:::li Streamlined pkg Count and Versions
Saving effort to implement more supply chain monitoring:

- Minimize count while covering mainstream development and system operation scenarios
- Minimize software versions while covering actively maintained mainstream versions
- Software and versions not covered by pkg are met by introducing other ecosystems
:::

:::li Reduce Overhead
Lower overhead of download size, load time, and startup time
:::

:::li Minimize Environment Changes
Minimize changes to the environment; if changes are unavoidable, explicitly state them to avoid introducing surprises that may cause bugs (No surprise).
:::
::::

## [`x pkg`](/pkg/.md) vs System Package Managers

System package managers refer to apt, dnf/yum, pacman, etc., provided by system distribution vendors.

::::ul
:::li Advantages of System Package Management
1. Relatively stable and reliable, highest integration with the operating system
2. x-cmd has already enhanced daily use in module form: [apt](/mod/apt.md)/[yum](/mod/yum.md)/[dnf](/mod/dnf.md)/[pacman](/mod/pacman.md)
:::
::::

### Limitations of System Package Management

::::ul
:::li Requires Root Privileges
- In production-level operation scenarios, root privileges are sometimes not available, or their use is discouraged
- Updating software A may incidentally update a series of system dependencies B, C, D, and these dependency updates may cause existing software to malfunction, increasing variables that disrupt system stability
- In operation scenarios, software issues caused by system dependency updates have been observed, unfortunately occurring during delivery or customer demo sites
- It's not worth risking system dependency changes for a jq, fzf, or traceroute
- High risk leads to low work efficiency
:::

:::li Old System Versions
Taking fzf as an example, the latest version on October 9, 2024 is <u>0.55.0</u>:

| System | fzf Version |
|--------|-------------|
| ubuntu 22.04 (LTS, supported until 2027) | 0.29.0 |
| ubuntu 24.04 | 0.44.1 |

- Updates for different software in differently positioned system distributions are the result of scenario positioning and release/review cost trade-offs
- Different usage scenarios require different most suitable installation methods; accommodating this diversity brings usage costs, [x install](/install/.md) exists to reduce this cost
- Too old software versions reduce work efficiency and cause users to encounter known bugs
- Inconsistency causes many potential bugs and usage issues: unsupported parameters in intermediate tools in scripts, unknown parameter errors encountered by users, difficult-to-reproduce failures caused by parameter expiration
:::
::::

### Summary

The above tool details are not where you want to spend time at work. x-cmd pkg, by simply occupying HOME directory space, can:

- Keep tool versions consistent at a given time
- Use newer version features under safe conditions
- Minimize encountering known bugs in old versions

## [`x pkg`](/pkg/.md) vs nix | brew

1. Not available on Windows
2. Although root is not needed for use, installation requires root
3. Operations personnel do not have root privileges, or are required to minimize root usage to reduce impact on system dependencies; therefore naturally cannot install nix and brew in operation target environments
4. Installation overhead is quite large, not suitable for use in small containers

## [`x pkg`](/pkg/.md) vs [pixi](/mod/pixi.md) | [asdf](/mod/asdf.md) | [pkgx](/mod/pkgx.md)

| feature | pixi | [`x pkg`](/pkg/.md) | asdf |
| --- | --- | --- | --- |
| Development Language | rust | posix shell | bash |
| Release compressed size and dependencies | 10MB | less than 1.5MB | 3.3MB |
| Total software | 30000+ | 600+ | 800+ |
| alpine container | Many common tools cannot run | Except for极少数 (jíshǎoshù) tools, all can run | Cannot run, requires bash and git installation |
| Ecosystem maintenance | conda, commercial and community | x-cmd team | community |

### Comparison Notes

::::ul
:::li Alpine Indicator
- Heavy users of Alpine containers, therefore applicability within Alpine containers is a key design indicator
- Theoretically, container users should not directly enter containers for operations; but in actual testing and development scenarios, this need is hard to avoid
:::

:::li Pixi
- Pixi based on conda ecosystem: large quantity, high quality
- Developed with Rust: excellent in size, startup efficiency, and user experience
- Pixi's current biggest problem is that many common tools cannot be used on Alpine (such as jq)
- Conda ecosystem not available on OpenBSD, FreeBSD, NetBSD; which has always been x-cmd pkg's goal
- x-cmd currently views pixi as complementary to pkg: some x-cmd modules use tools on pixi, such as [btop](/mod/btop.md), [htop](/mod/htop.md), these packages and tools are not introduced in x-cmd pkg
:::

:::li pkgx
- Great tool, initiated by Brew's developer, developed with Typescript
- Total packages around 1500+
- Biggest problem: cannot be used on Windows and Alpine
- Provides pkgx module to help interested users quickly install and enable, with added TUI
:::
::::

### Complementarity with the Above Ecosystems and Development Guidelines

The software in this section is closest to x-cmd pkg's target scenarios and design philosophy. Future development guidelines:

1. Control pkg's management scope; software perfectly covered by pixi/conda and pkgx will not be introduced by pkg under the premise of point 2 below
2. Reduce user choice costs:
   - Strengthen [x install](/install/.md), unify tool/package names, all installation methods at a glance
   - Through module packaging, comprehensively evaluate and use the best, fastest, and safest usage methods
   - Unless there are significant factors such as system environment impact or security, try not to let users纠结 (jiūjié) whether package xx is better using pkg, pixi, or pkgx

### asdf

**With asdf as a shining example, why develop x-cmd pkg**

::::ul
:::li Bash Dependency
asdf is developed in bash and requires bash in the environment
:::

:::li Git Dependency
asdf installation depends on git:

- asdf is oriented toward development scenarios, so depending on git is a technically reasonable decision
- x-cmd assumes operation scenarios:
  - Git is rarely pre-installed on operation machines - the assumed minimal environment is Alpine image
  - In 2022, no portable git solution or mature alternative was found - until the jj project and pixi project emerged; currently [asdf module](/mod/asdf.md) solves the git dependency problem based on this
  - To install a tool software possibly less than <u>1MB</u> by downloading and installing <u>40MB+</u> of git, this overhead is quite large
:::

:::li Network Issues
asdf's metadata is managed by git, and many software package download addresses are outside China; therefore it is difficult to accelerate network for China region.
:::
::::

**x-cmd provides [asdf module](/mod/asdf.md)** to enhance asdf usage experience

1. Provides TUI for users to browse and install packages/tools interactively
2. When local environment has no git, x-cmd uses pkg to download jj to replace asdf's git dependency:
   - Does not install jj to reduce environmental impact
   - If you need to use jj directly in the current environment, you can use `x env try jj`; if you need to install in current user space, you can use `x env use jj`
3. Once the asdf module is activated, x-cmd automatically loads asdf configuration, users no longer need to manage asdf startup code in shell configuration files

**Unique Value of asdf**

asdf's internal implementation uses nvm/rbenv/pyenv, so it can recognize their configuration files:

- The above tools have accumulated a large number of developer users
- x-cmd's env tool does not兼容 (jiānróng) such configuration files; asdf will be a worry-free and effective all-in-one tool
- Currently, x-cmd does not use asdf's packages and tools except in the asdf module

:::details Other Usage Methods {open}
1. Directly use `x install asdf` to install asdf
2. If the environment lacks git that asdf depends on, x-cmd will install git through its own package management system without affecting the global environment
3. Designed asdf module, directly use `x asdf`, if asdf module is not locally available, it will automatically trigger official asdf installation
:::

## Other Interesting Directions

::::ul
:::li wasm
- Closely monitoring wasm progress
- x-cmd has added [wasmer](/pkg/wasmer.md), [wasmedge](/pkg/wasmedge.md), [wasmtime](/pkg/wasmtime.md)
- Current wasm runtime size is not small, and startup and runtime are still差强人意 (chāqiángrényì - barely satisfactory)
- Cross-platform unified security model is wasm's most important highlight - looking forward to this
:::

:::li cosmo
[cosmo](/mod/cosmo.md) is developed by legendary engineer [Justine Tunney](https://justine.lol), an amazing and highly complete project that has risen in recent years.

Recently added同名 (tóngmíng) module:
- Integrates some functions to solve common problems when using cosmo system
- Automatic download, and provides solutions for global and system installation of cosmo applications
- Provides TUI interactive application and command completion

Current [cosmo](/mod/cosmo.md) ecosystem provides more than 100 common tool software.
:::

:::li Containers and Isolation Technologies
Containers (docker, podman, bwrap) and chroot/proot:
- These tools and technologies are excellent, but can only be used on Linux
- Continuously monitoring rootless container
- x-cmd has demonstrated the power of these tools in modules
:::
::::

## Use [x install](/install/.md) Module to Choose All Above Installation Methods

1. Initially to collect all `curl | sh` form official installation scripts to avoid frequent searches for corresponding software official websites to copy and paste
2. Later planned to unify names of all common software that these tools can install (not all), then integrate into install module
3. Directly use `x install <software-name>` to install software
4. During installation, lists suitable installation methods for current system, users choose appropriate method
5. Workload is substantial, gradually being organized

## Further Reading

- Online interactive view of all currently collected pkgs: [pkg Interactive List](/pkg/.md)
- [install](/install/.md) for unified software catalog and listing corresponding data
- [Submit New pkg](/pkg/submit.md)

## FAQ

:::details Core Goals of x-cmd {open}
Many friends know x-cmd because it can download hundreds of software tools, but this is not x-cmd's essence and core goal.

1. Provide a small and robust posix-shell library that can be used in most current posix-shell environments
2. Based on 1, develop some traditional command lightweight encapsulations to enhance user experience
3. Allow users to deploy their or teammates' python/js scripts with one click, automatically solving download and dependency problems

At 2 and 3, encountered binary missing needing installation problems respectively. Solutions at project initiation two years ago:

1. If tools can be solved with shell and awk scripts, try to write modules to replace
2. Early provided statically compiled binaries, planned to carefully select 50 powerful and representative binaries, specially designed static-build module for this
3. As count increased, and static-build could not meet more needs, had to try developing pkg module two years ago
:::

:::details Package Management on Windows — scoop, winget, choco {open}
- Can only be used on Windows
- x-cmd has encapsulated corresponding modules, added completion and TUI interface
:::

:::details Summary {open}
1. x-cmd pkg's goal is to provide official security and source review, and provide binary software installation in a transparent way (github, npm)
   - x-cmd didn't want to do package management originally, but because it needs to install tools in minimal environment with minimal invasion (only depends on minimal basic posix command environment), pkg was designed with this goal
   - x-cmd/pkg never thought about replacing any existing third-party package management tools, let alone system package management tools
   - x-cmd pkg has 500 software, though still planning to increase, does not intend to become an all-round package management tool - only provides packages符合 (fúhé) x-cmd user scenarios and needs
   - Now pkg has another goal, to provide more行动力 (xíngdònglì) from open-source software for x-cmd's LLM module
2. x-cmd's technical essence is a bunch of shell libraries, so it uses `x <mod>` form to encapsulate and enhance existing package management tools, such as adding local and remote package information viewing and interaction, using open-source security intelligence (osv, kve, shodan) and tools (osv-scanner, grype) for vulnerability prevention, quickly setting proxy and switching mirrors:
   - System package management: [apt](/mod/apt.md), [yum](/mod/yum.md), [dnf](/mod/dnf.md), [pacman](/mod/pacman.md) ...
   - Development tool management: [asdf](/mod/asdf.md)
   - Third-party package management: [brew](/mod/brew.md), [scoop](/mod/scoop.md)
   - wasm system: [wasmer](/pkg/wasmer.md), [wasmedge](/pkg/wasmedge.md), [wasmtime](/pkg/wasmtime.md), etc.
   - [cosmo](/mod/cosmo.md) system
3. [install](/install/.md):
   - Initially to collect all `curl | sh` form official installation scripts
   - Now plans to unify names of all common software that these tools can install, integrate into install module
:::
