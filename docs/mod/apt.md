---
url: /mod/apt.md
---
# x apt

Debian/Ubuntu apt command enhancement tool.

Provides interactive UI, mirror management, proxy settings, vulnerability scanning, and more.

Wraps commands requiring sudo privileges to ensure unified `x apt <subcmd>` format.

## Examples

Use the interactive app to search for all available packages

```sh
x apt
```

Set the apt mirror source to Tsinghua University mirror source (TUNA)

```sh
x apt mirror set tuna
```

List the available mirror source

```sh
x apt mirror ls
```

Install curl using apt

```sh
x apt install curl
```

Use OSV-Scanner to check for existing vulnerabilities in installed software package dependencies

```sh
x apt osv
```

Update list of available packages

```sh
x apt update
```

## Usage

```sh
x apt [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | extends `apt` subcmd or options |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x apt osv](/mod/apt/osv.md) | Use OSV-Scanner to check for existing vulnerabilities in installed software package dependencies |
| [x apt mirror](/mod/apt/mirror.md) | Setting the apt mirror for debian/ubuntu |
| [x apt proxy](/mod/apt/proxy.md) | Display or change the current proxy used for apt |
| [x apt fz](/mod/apt/fz.md) | Using fzf as an interactive UI to select the applications you want to install |
| [x apt install](/mod/apt/install.md) | Installing software or applications |
| [x apt ls](/mod/apt/ls.md) | List installed software |
| [x apt la](/mod/apt/la.md) | Listed installable software, equivalent to `x apt ls -A` |
