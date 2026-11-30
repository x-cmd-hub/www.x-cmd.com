---
url: /mod/asdf.md
---
# x asdf

asdf is an extensible version manager supporting installations of various development language environments and software tools such as Ruby, Node.js, Elixir, and Erlang.


::: tip
The asdf ecosystem relies on git commands, so if git is missing from your environment, you may encounter failures when using asdf to install certain software.
:::

::: tip The asdf module now supports versions of asdf rewritten in Go (v0.16.0 and above).
Compared to the previous Bash-based implementation (such as v0.15.0 and earlier), the new version introduces significant structural changes.

Users are encouraged to read the official upgrade guide to ensure a smooth transition: https://asdf-vm.com/guide/upgrading-to-v0-16.html
:::


## Examples

Open the interactive app search software and proceed with the installation

```sh
x asdf
```

Install and use Node.js in the global environment

```sh
x asdf use nodejs
```

Uninstall the installed Node.js

```sh
x asdf unuse nodejs
```

Deactivate asdf，so that the software installed by asdf cannot be run directly

```sh
x asdf --deactivate
```

## Usage

```sh
x asdf [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | extends `asdf` subcmd or options |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x asdf --install](/mod/asdf/--install.md) | Install the specified version of asdf |
| [x asdf --uninstall](/mod/asdf/--uninstall.md) | Uninstall asdf and remove related data (the .asdf directory in the HOME directory). |
| [x asdf --activate](/mod/asdf/--activate.md) | Activate asdf, allowing globally installed software to run directly |
| [x asdf --deactivate](/mod/asdf/--deactivate.md) | With asdf deactivated, the newly launched shell won't automatically load asdf's environment variables, like PATH.  This means any software globally installed via asdf will be inaccessible. |
| [x asdf --upgrade](/mod/asdf/--upgrade.md) | Update Asdf to the latest version. |
| [x asdf ls](/mod/asdf/ls.md) | List installed software |
| [x asdf lr](/mod/asdf/lr.md) | Listed installable software |
| [x asdf use](/mod/asdf/use.md) | Download the plugin of the specified package, install the specified version, and set it as the global version.(Enhanced function, equivalent to plugin add + install + set --home) |
| [x asdf unuse](/mod/asdf/unuse.md) | Uninstall the specified package and remove its plugin.(equivalent to plugin remove) |
| [x asdf ddgo](/mod/asdf/ddgo.md) | Search software related information fron offical github repo by using DuckDuckGo |
| [x asdf ddgoai](/mod/asdf/ddgoai.md) | Summarize content list about asdf software using DuckDuckGo and AI module |
| [x asdf --](/mod/asdf/--.md) | Run the asdf command directly |
