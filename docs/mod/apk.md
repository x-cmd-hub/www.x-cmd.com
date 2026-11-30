---
url: /mod/apk.md
---
# x apk

Alpine Package Keeper (apk) command enhancement tool.

Provides interactive UI, mirror management, proxy settings, vulnerability scanning, and more.

## Examples

Use the interactive app to search for all available packages

```sh
x apk
```

Set the apk mirror source to Tsinghua University mirror source (TUNA)

```sh
x apk mirror set tuna
```

List the available mirror source

```sh
x apk mirror ls
```

Install curl using apk

```sh
x apk install curl
```

Use OSV-Scanner to check for existing vulnerabilities in installed software package dependencies

```sh
x apk osv
```

Update list of available packages

```sh
x apk update
```

## Usage

```sh
x apk [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | extends `apk` subcmd or options |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x apk osv](/mod/apk/osv.md) | Use OSV-Scanner to check for existing vulnerabilities in installed software package dependencies |
| [x apk mirror](/mod/apk/mirror.md) | Setting the apk mirror for debian/ubuntu |
| [x apk proxy](/mod/apk/proxy.md) | Display or change the current proxy used for apk |
| [x apk install](/mod/apk/install.md) | Install software tools (interactive APP is used by default in an interactive environment). |
| [x apk fz](/mod/apk/fz.md) | Using fzf as an interactive UI to select the applications you want to install |
| [x apk ls](/mod/apk/ls.md) | List installed software |
| [x apk la](/mod/apk/la.md) | Listed installable software |
