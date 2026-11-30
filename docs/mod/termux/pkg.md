---
url: /mod/termux/pkg.md
---
# x termux pkg

An enhanced version of Termux pkg command.

## Examples

Interactively search and select packages to install, equivalent to running x termux pkg --fz

```sh
x termux pkg
```

Install vim using termux pkg

```sh
x termux pkg install vim
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x termux pkg mirror](#x-termux-pkg-mirror) | Manage and switch software sources; equivalent to the termux-change-repo command |
| [x termux pkg snap](#x-termux-pkg-snap) | Automatically install missing packages in Termux and execute the desired command. Useful for quick command usage without manual installation. |
| [x termux pkg autoclean](#x-termux-pkg-autoclean) | Remove all outdated packages from apt cache |
| [x termux pkg clean](#x-termux-pkg-clean) | Remove all packages from apt cache |
| [x termux pkg files](#x-termux-pkg-files) | Show all files installed by packages |
| [x termux pkg install](#x-termux-pkg-install) | Install specified packages |
| [x termux pkg list-all](#x-termux-pkg-list-all) | List all packages available in repositories |
| [x termux pkg list-installed](#x-termux-pkg-list-installed) | List installed packages |
| [x termux pkg reinstall](#x-termux-pkg-reinstall) | Reinstall specified installed packages at the latest version |
| [x termux pkg search](#x-termux-pkg-search) | Search package by query, for example by name or description part |
| [x termux pkg show](#x-termux-pkg-show) | Show basic metadata, such as dependencies |
| [x termux pkg uninstall](#x-termux-pkg-uninstall) | Uninstall specified packages. Configuration files will be left intact |
| [x termux pkg upgrade](#x-termux-pkg-upgrade) | Upgrade all installed packages to the latest version |
| [x termux pkg update](#x-termux-pkg-update) | Update apt databases from configured repositories |
| [x termux pkg help](#x-termux-pkg-help) | Print help information for the pkg command |


### x termux pkg mirror

Manage and switch software sources; equivalent to the termux-change-repo command


- **Usage**:

```sh
x termux pkg mirror
```

### x termux pkg snap

Automatically install missing packages in Termux and execute the desired command. Useful for quick command usage without manual installation.


- **Usage**:

```sh
x termux pkg snap <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | desired command |


### x termux pkg autoclean

Remove all outdated packages from apt cache


- **Usage**:

```sh
x termux pkg autoclean
```

### x termux pkg clean

Remove all packages from apt cache


- **Usage**:

```sh
x termux pkg clean
```

### x termux pkg files

Show all files installed by packages


- **Usage**:

```sh
x termux pkg files <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | packages |


### x termux pkg install

Install specified packages


- **Usage**:

```sh
x termux pkg install|i <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | packages |


### x termux pkg list-all

List all packages available in repositories


- **Usage**:

```sh
x termux pkg list-all
```

### x termux pkg list-installed

List installed packages


- **Usage**:

```sh
x termux pkg list-installed
```

### x termux pkg reinstall

Reinstall specified installed packages at the latest version


- **Usage**:

```sh
x termux pkg reinstall <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | packages |


### x termux pkg search

Search package by query, for example by name or description part


- **Usage**:

```sh
x termux pkg search <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | query |


### x termux pkg show

Show basic metadata, such as dependencies


- **Usage**:

```sh
x termux pkg show <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | packages |


### x termux pkg uninstall

Uninstall specified packages. Configuration files will be left intact


- **Usage**:

```sh
x termux pkg uninstall <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | packages |


### x termux pkg upgrade

Upgrade all installed packages to the latest version


- **Usage**:

```sh
x termux pkg upgrade
```

### x termux pkg update

Update apt databases from configured repositories


- **Usage**:

```sh
x termux pkg update
```

### x termux pkg help

Print help information for the pkg command


- **Usage**:

```sh
x termux pkg help
```