---
url: /mod/choco/cookbook-1.md
---

# x choco - Simplify Windows Package Management Using Chocolatey

## Introduction

The `x choco` module is a command-line tool designed for Windows system developers and administrators. It leverages the powerful Chocolatey package manager to simplify the installation, updating, and uninstallation of Windows software. `x choco` runs in environments like WSL2 or Git Bash without switching to PowerShell, improving work efficiency.


## Main Features

`x choco` provides the following core features:

::::ul

::: li **Package installation**
Use `install` for packages from Chocolatey feeds or local `nuspec` / `nupkg` files.

```bash
# Install package from Chocolatey source
x choco install <package_name>

# Install from local nuspec file
x choco install <path/to/nuspec>

# Install from local nupkg file
x choco install <path/to/nupkg>
```
:::

::: li **Uninstall**
Use `uninstall` to remove one or many packages (or `all`—use carefully).

```bash
# Uninstall single package
x choco uninstall <package_name>

# Uninstall multiple packages
x choco uninstall <package_name1> <package_name2> ...

# Uninstall all packages (use with caution!)
x choco uninstall all
```
:::

::: li **Proxy settings**
`x choco proxy` configures HTTP/HTTPS proxies for restricted networks.

```bash
# Configure proxy (example)
x choco proxy --http-proxy http://your_proxy:port --https-proxy http://your_proxy:port
```
:::

::: li **Elevated runs**
Use `x choco admin` when a Chocolatey operation must run as administrator.

```bash
# Install package with admin privileges
x choco admin install <package_name>
```
:::

::: li **Native `choco` passthrough**
`x choco -- <choco_command>` forwards to the stock Chocolatey CLI for full feature coverage.

```bash
# Execute native choco search command
x choco -- search <keyword>
```
:::

::::


## Advanced Usage

### Configuration Files

(This section can be supplemented with explanations about configuration files, such as how to configure default sources and how to manage multiple configuration files for different environments.)


### Completion Hints

`x choco` provides command completion functionality, making it convenient for users to quickly input commands and parameters. (This section can be supplemented with instructions on how to enable completion hints.)


## Examples

Here are some usage examples for `x choco`:

::::ul

::: li Install Git

```bash
x choco install git
```
:::

::: li Uninstall Node.js

```bash
x choco uninstall nodejs
```
:::

::: li Search for packages containing "python"

```bash
x choco -- search python
```
:::

::: li Update Chocolatey with admin privileges

```bash
x choco admin upgrade chocolatey
```
:::

::::


## Summary

The `x choco` module greatly improves Windows system package management efficiency by simplifying Chocolatey usage. It is easy to use, powerful, and ideal for Windows developers and system administrators. Please visit [https://x-cmd.com](https://x-cmd.com) for more information.
