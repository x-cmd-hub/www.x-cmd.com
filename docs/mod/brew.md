---
url: /mod/brew.md
---
# x brew

Enhanced Homebrew command wrapper for macOS and Linux package management.

Provides convenient subcommands for installing, listing packages,

managing mirrors, proxies, and analytics.

## Examples

Example: Select software to install using TUI application

```sh
x brew
```

Example: Install multiple packages with brew

```sh
x brew install curl wget git
```

Example: List all installed packages

```sh
x brew ls
```

Example: List all installable Homebrew casks

```sh
x brew lr --casks
```

Example: Set up Tsinghua Source for Homebrew

```sh
x brew mirror set tuna
```

Example: Disable brew analytics to minimize privacy risks

```sh
x brew analytics off
```
## Introduction



The brew module is dedicated to enhancing the Homebrew user experience on the command line. It provides additional useful features such as changing Homebrew download sources, setting up proxies, and viewing download data.



## Protect Privacy by Disabling Homebrew Analytics



By default, Homebrew [collects user usage data](https://docs.brew.sh/Analytics) (such as software installation, uninstallation, and update data) to better optimize the software installation and usage experience. We recommend that users disable this feature to protect their privacy.


```bash
x brew a off
```



## Enhanced Features


1. `x brew mirror` : Manages Homebrew mirror sources and helps users switch between various mirrors like Alibaba, Tsinghua, and USTC.
2. `x brew proxy` : Unlike mirror, proxy is used to set up Homebrew proxies. You can set a global proxy or a proxy effective only for the current Shell session.
3. `x brew analytics data` :
   - Retrieves software download data from Homebrew's official statistics via the [Homebrew Formulae](https://formulae.brew.sh/analytics/) website.
   - Data can be output in JSON or CSV format using `--json|--csv` parameters.
   - By default, it opens the x-cmd specific CSV app in TUI format, presenting the data in a table sorted by download volume in descending order.
4. `x brew` | `x brew analytics` : Alternatively, you can simply use `x brew` or `x brew analytics` to interactively select the applications to install and view download data through an interactive UI.

## Usage

```sh
x brew
```