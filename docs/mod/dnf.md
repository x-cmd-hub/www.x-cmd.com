---
url: /mod/dnf.md
---
# x dnf

dnf command enhancements

## Examples

Use the interactive app to search for all available packages

```sh
x dnf
```

Set the mirror source of dnf to Aliyun mirror

```sh
x dnf mirror set ali
```

List the available mirror source

```sh
x dnf mirror ls
```

Install curl using dnf

```sh
x dnf install curl
```

Set the proxy used for dnf

```sh
x dnf proxy use http://127.0.0.0:8888
```
## introduce



The goal of the dnf module is to enhance the user experience of using dnf on the command line. This is primarily manifested in the following aspects:


1. Interactive UI:
    - Provide system-supported interactive lists for installing software packages, aiding users in conveniently searching for packages and reducing input errors.
    - For selected packages, users can choose to install, reinstall, or view information, among other actions.
2. Mirror Source Replacement: Using the `dnf mirror` command enables swift replacement of suitable dnf mirror sources, streamlining the cumbersome configuration process and thereby enhancing the download speed of software packages. (Currently only supporting Fedora and CentOS, with plans to support more distributions in the future).
3. Proxy Usage: Offer the proxy command to afford users greater flexibility in managing dnf proxy settings.
4. For commands requiring root permissions, we have encapsulated them using the sudo module, omitting the need for the sudo prefix and ensuring all command formats conform to `x dnf {subcmd}`. Of course, non-root users still need to provide the sudo password when executing these commands.

## Usage

```sh
x dnf [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | extends `dnf` subcmd or options |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x dnf fz](/mod/dnf/fz.md) | Using fzf as an interactive UI to select the applications you want to install |
| [x dnf install](/mod/dnf/install.md) | Install applications using dnf |
| [x dnf mirror](/mod/dnf/mirror.md) | Setting the dnf mirror for debian/ubuntu |
| [x dnf proxy](/mod/dnf/proxy.md) | Display or change the current proxy used for dnf |
