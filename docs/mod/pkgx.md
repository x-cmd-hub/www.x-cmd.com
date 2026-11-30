---
url: /mod/pkgx.md
---
# x pkgx

pkgx is an independent, lightweight Universal Tool Runner that helps developers obtain and run any open-source tool directly without the need for prior installation or configuration.

It aims to address the issues of "versioning" and "instant availability" in the development environment, and its official website is https://pkgx.dev/

## Examples

Use the interactive app to search for all available packages, equivalent to `x pkgx ls`

```sh
x pkgx
```

Use the bun software without installing or registering it in the system and without modifying the PATH

```sh
x pkgx bun --eval 'console.log("hello world")'
```

Add fzf to the current execution environment so that the fzf command can be executed directly

```sh
eval "$(x pkgx +fzf)"
```

Equivalent to the 'pkgx --help' command

```sh
x pkgx -- --help
```

## Usage

```sh
x pkgx [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | extends `pkgx` subcmd or options |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x pkgx --install](/mod/pkgx/--install.md) | Install the specified version of pkgx |
| [x pkgx --uninstall](/mod/pkgx/--uninstall.md) | Uninstall pkgx |
| [x pkgx --activate](/mod/pkgx/--activate.md) | Activate pkgx |
| [x pkgx --deactivate](/mod/pkgx/--deactivate.md) | Deactivate pkgx |
| [x pkgx --upgrade](/mod/pkgx/--upgrade.md) | Update pkgx to the latest version. |
| [x pkgx ddgo](/mod/pkgx/ddgo.md) | Search the docs.pkgx.sh website for the specified content |
| [x pkgx ls](/mod/pkgx/ls.md) | List the packages supported by pkgx |
| [x pkgx --](/mod/pkgx/--.md) | Run the pkgx command directly |
