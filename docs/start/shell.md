---
url: /start/shell.md
---

# X-CMD Runtime Modes on POSIX and Non-POSIX Shells

🎯 This document describes how x-cmd runs on shells like `dash`, `bash`, `zsh`, `fish`, `nushell`, and `elvish`.

## POSIX Shell

x-cmd uses POSIX-compatible shell syntax to run on most systems in the lightest and most efficient way.

:::tip About POSIX Standards
This document uses the distinction between POSIX Shell and Non-POSIX Shell as an easy-to-understand explanation for users, without delving into POSIX standard specifications.
:::

During development, x-cmd aims to leverage the commonalities of mainstream POSIX Shell implementations. For example, the `local` keyword, while not part of the POSIX standard, is supported by most POSIX Shells except `KSH AJM 93` (a ksh variant). Therefore, to improve engineering capabilities and runtime efficiency, x-cmd widely uses `local` and abandons the possibility of running as a library on KSH AJM 93.

## Two Runtime Modes

::::ul
:::li Library Function Mode
Run x-cmd directly as functions in the shell.

**Advantages:**
- **Low startup overhead**: x-cmd code executes directly in the current shell process without spawning additional processes
- **Convenient state sharing**: Changes made by x-cmd application modules can be passed directly via shell variables without inter-process communication
:::

:::li External Command Mode
Launch a `POSIX Shell` as the runtime to use x-cmd.

For `Non-POSIX Shells`, since they cannot directly run x-cmd code, the system shell is used to call x-cmd as an external command.

**Actual Experience:**
- The system shell (/bin/sh) starts and runs very fast. x-cmd is organized with strict lazy loading, resulting in minimal latency
- Most x-cmd use cases are TUI applications (such as `x ollama`, `x gh`, `x ls`), which work fully in external command mode
- Compared to network latency, process startup overhead is negligible
:::
::::

## POSIX Shell -- Default Library Function Mode

In bash, dash, ash, and zsh, x-cmd runs in **Library Function Mode** by default.

::::ul
:::li Bash
`Bash` is the most common `POSIX Shell`, widely used in Linux and Unix-like environments.

**Bash 4/5**
- Mainstream Linux distributions and WSL provide Bash 4 or Bash 5 by default
- `Git for Windows` has used Bash 5 by default since 2023
- Bash in the `cosmo` ecosystem is also Bash 5

**Bash 3**
- MacOS's default `/bin/sh` is still based on Bash 3. Due to GPLv3 license restrictions, it's unlikely to be upgraded soon
- x-cmd has made corresponding workarounds and adaptations in the code
:::

:::li Zsh
Both MacOS and Kali Linux ship with `zsh` as the default login shell, offering powerful interactive capabilities and rich extension features.

zsh behaves differently from bash, ash, and dash in several ways. x-cmd adapts to these differences by leveraging strengths and avoiding weaknesses.
:::

:::li Dash
Debian and its derivative distributions (Ubuntu, Kali, Manjaro, etc.) use `dash` as `/bin/sh` by default. dash is a typical lightweight shell that runs extremely fast but lacks some advanced features.
:::

:::li Ash
The default shell for `BusyBox` and `Alpine`, widely used in Docker and lightweight Linux distributions. It's the preferred shell for minimal Linux systems.
:::
::::

## Non-POSIX Shell -- Default External Command Mode

x-cmd supports the following shells in **External Command Mode**, with adjustments made for each shell's design characteristics:

::::ul
:::li [nushell](/start/nushell.md)
Uses data-driven pipeline design with excellent data processing capabilities that align well with x-cmd's data flow philosophy.
:::
:::li [elvish](/start/elvish.md)
A functional shell with `Lisp`-style syntax, unique and innovative.
:::
:::li [xonsh](/start/xonsh.md)
A shell that combines Python syntax, offering both shell features and direct Python code execution.
:::
:::li [fish](/start/fish.md)
Excellent design trade-offs, providing rich completions and efficient interactive experience by default.
:::
:::li [tcsh](/start/tcsh.md)
FreeBSD's default login shell, featuring word-based data stream processing.
:::
:::li [powershell](/start/powershell.md)
Windows' pre-installed shell with support for object pipeline passing. Learn more about [modules](/mod/.md)
:::
::::

## FAQ

:::details Ksh Support Status {open}
x-cmd currently has limited support for Ksh (KornShell), particularly PD Ksh (OpenBSD's default shell).

- Due to Ksh 93's lack of `local` keyword support, compatibility issues significantly impact the codebase, so it's not a priority for support in the short term
- KSH AJM 93u has function variable scope issues, making library mode support unlikely, though external command mode compatibility is possible
- OpenBSD has not been fully tested, and the PKG system has not been ported to OpenBSD or FreeBSD, so PD Ksh adaptation is not currently prioritized

If you have requirements, please [submit an issue or email feedback](/start/community.md).
:::
