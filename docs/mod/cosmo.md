---
url: /mod/cosmo.md
---
# x cosmo

The cosmo suite of applications refers to software tools compiled with the Cosmopolitan C Library. Cosmopolitan, an open-source project developed by Justine Tunney, aims to compile C/C++ programs into universal binaries capable of running across multiple operating systems like Windows, Linux, and macOS, all without the need for virtual machines or interpreters.

For more information about the Cosmopolitan project, please visit https://justine.lol/cosmopolitan/


::: tip
"x cosmo &lt;bin&gt;" by default utilizes the APE loader (automatically downloaded upon first use) to execute the binary, equivalent to "x cosmo --aperun &lt;bin&gt;".
:::


## Examples

Interactive selection of program to use

```sh
x cosmo
```

Use cosmo's lua

```sh
x cosmo lua
```

Install lua to the specified directory

```sh
x cosmo -i lua <target directory>
```

Use TUI to select a directory from the list of directories in the current PATH variable and install `make` to that directory

```sh
x cosmo -i make
```
## introduce



The cosmo module is designed to help users quickly install and utilize binary files built with the [Cosmopolitan Libc](https://github.com/jart/cosmopolitan).



:::info

Cosmopolitan Libc makes C a build-once run-anywhere language, like Java, except it doesn't need an interpreter or virtual machine.

Instead, it reconfigures stock GCC and Clang to output a POSIX-approved polyglot format that runs natively on Linux + Mac + Windows + FreeBSD OpenBSD + NetBSD + BIOS with the best possible performance and the tiniest footprint imaginable.

It is created by a legendary programmer, [Justin Tunney](https://justine.lol/). Look on her works, yet Mighty, and Despair !

:::



This module uses the cosmo APE loader by default to run binary files:


- Avoids startup problems encountered when running cosmo binaries directly in environments such as WINE and WSL
- This method takes less time to start



In addition, the module also provides:


- Interactive UI: Enter x cosmo to list all cosmo binaries in an interactive list, helping users search more conveniently and reduce input errors.
- Global installation: Users can use the x cosmo -i command to install the binary to the /usr/bin directory without specifying a loader to execute.
- Module integration: Some x-cmd modules have integrated cosmo binaries. For example, user can use `x make` and `x qjs` to use make and qjs cosmo binary.

## Usage

```sh
x cosmo [SUB_COMMAND] <#1> <#2>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | application name |
| `#2` | argument of the program |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x cosmo use](/mod/cosmo/use.md) | Install the tool into the current user's global environment |
| [x cosmo unuse](/mod/cosmo/unuse.md) | Cancel the use of the specified program in the global environment |
| [x cosmo --install](/mod/cosmo/--install.md) | Install the application to the specified directory |
| [x cosmo --ape](/mod/cosmo/--ape.md) | Use and Registration APE Loader |
| [x cosmo --run](/mod/cosmo/--run.md) | Run the specified application of the cosmo series |
| [x cosmo --add](/mod/cosmo/--add.md) | Install and deploy the specified application |
| [x cosmo --ll](/mod/cosmo/--ll.md) | List all available applications |
| [x cosmo --ls](/mod/cosmo/--ls.md) | List applications in interactive mode |
| [x cosmo --which](/mod/cosmo/--which.md) | Get the installation path of the specified application |
| [x cosmo --author](/mod/cosmo/--author.md) | View more information about the authors of Cosmopolitan |
