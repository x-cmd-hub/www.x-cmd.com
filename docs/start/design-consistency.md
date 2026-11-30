---
url: /start/design-consistency.md
---

# x-cmd Philosophy -- Best-Effort Consistency

The complexity of command lines stems from 40 years of accumulated naming and interaction conflicts. Imagine if every application in an operating system had a different way to close. x-cmd tries to alleviate this problem, providing users with a gentle migration and exploration curve.

## Concepts and Behaviors Introduced and Heavily Used in x-cmd

::::ul
:::li use/try Terminology
In x-cmd modules, the terms `use` and `try` are intentionally reused:

- `use`: Sets globally effective
- `try`: Only effective in the current shell session

Example:
```bash
# Use jq directly in all x-cmd shell sessions
x env use jq

# Only use jq in the current session, without affecting other sessions
x env try jq
```
:::

:::li Application Scenarios
In addition to the env/pkg modules, the following modules also use these concepts:

| Category | Module |
|----------|--------|
| Theme Management | [`x theme`](/mod/theme.md), [`x starship`](/mod/starship.md), [`x ohmyposh`](/mod/ohmyposh.md) |
| Package Management | [`x pixi`](/mod/pixi.md) ([`x pixi use <pkg>`](/mod/pixi.md)), [`x asdf`](/mod/asdf.md) ([`x asdf use <pkg>`](/mod/asdf.md)), [`x cosmo`](/mod/cosmo.md) ([`x cosmo use <pkg>`](/mod/cosmo.md)) |
:::
:::

:::li Why not install/setup?
Deliberately avoiding terms like `install`, `setup`, or even `global`. These terms are widely used but interpreted differently by different commands, leading to significant deviations.

x-cmd tries (though difficult) to avoid the concept of "installation" in technical documentation, instead expanding it into actual behaviors (such as downloading, applying, loading binary paths in PATH) to clearly illustrate the difference - how x-cmd carefully avoids or reduces software impact on the environment and system compared to traditional behaviors.
:::

:::li `-h` and `--help`
The behavior of the `-h` and `--help` parameters was only fully determined in the last two years:

1. They are subcommands, though they look like parameters (starting with `-`)
2. Return 0, not 1, 64, or other codes
3. Highlighted output in TTY; plain text otherwise
4. JSON and YAML formats will be provided on demand in the future

This subcommand returns standard help documentation, usually with tldr examples and parameter descriptions. Each parameter description typically occupies one line; if a second line appears, it is supplementary information, with second and subsequent lines shown in gray.
:::
::::

:::details Target Users of Help Documentation {open}
Help documentation does not provide excessive explanation for human users and beginners:

1. For users already familiar, who have basic mental models and can transfer existing knowledge while exploring new usages
2. For LLMs. x-cmd's LLM Agent collects this information to accurately understand command usage, prepare required content for users, and ultimately generate correct commands
:::

## SIGINT Interrupt Behavior

::::ul
:::li Returns 130 on Interrupt
When the user presses Ctrl+C or a process is interrupted by SIGINT, the function exit code is uniformly 130.
:::

:::li Interrupt Interception and Scene Protection
If a program intercepts the 130 exit code (e.g., for rollback operations), x-cmd ensures these interception behaviors are available. In this regard, Zsh's default interactive mode behavior has been modified to be consistent with other POSIX Shells.
:::
::::

## Parameter Errors

1. Returns 64 when parameter format is incorrect
2. Some parameters are incorrect based on current state, usually classified as 1 or other return values; but in some cases, assuming the user provided invalid parameters knowing the current state, 64 is returned

## Module Configuration `--cfg` Subcommand

A recent unified behavior: in configurable modules, configuration applications are uniformly opened via the `--cfg` subcommand.

Previously, `--init` and `init` subcommands were also provided, but the term `init` is too common and may conflict with some native command subcommands.

`cfg` is a carefully selected term, usually an abbreviation of `config` (commonly abbreviated as `conf`), plus the `--` prefix, reducing possible conflicts.

## TTY and Non-TTY Behavior

1. In TTY environments, try to open graphical applications or provide colored output

## fz Subcommand

Very keen on using fzf to write information-intensive applications for modules. However, x-cmd first considers particularly stringent environments (environments where fzf cannot be used).

Therefore, TUI written in awk will still be retained and developed in corresponding modules, even set as default applications. Users who want to open fzf-written applications can uniformly use the `fz` subcommand:

```bash
x ccal fz  # x ccal
```

## ls Subcommand

Following the principle that `ls` is an abbreviation for `list`, a subcommand like `ls` is provided in most modules for querying information.

Generally, data processed by `ls` is provided in table form; a table TUI application is opened, allowing users to easily view and operate.

For non-TTY scenarios, `ls` output will be TSV, a data structure very convenient for awk processing. Additionally, `--json` or `--yml` formats are usually provided.

## setup / tdown Pair

For the paired semantics of "establish an environment" and "tear it back down", x-cmd uniformly uses the `setup` / `tdown` pair:

- `setup`: prepare the environment (write config, add to PATH, initialize state, etc.)
- `tdown`: short for `teardown` — we believe the pronunciation and letter correspondence of `tdown` matches `teardown` itself most naturally, so we've made it a convention

Why not stick with the more common `install` / `uninstall` or `setup` / `cleanup`:

- `install` / `uninstall` carry strong "system-level install" baggage, which doesn't match x-cmd's actual behavior of "on-demand fetch, current-session use"
- `tdown` maps directly to `teardown`, avoiding the unease that `un-`-style negation prefixes can carry
- `tdown` reads naturally — `t` for "tear", `down` for "down" — staying closest to the original word

Example:

```bash
x agent setup
x agent tdown
```
