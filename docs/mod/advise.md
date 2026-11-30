---
url: /mod/advise.md
---
# x advise

Through the advise jso, provide the current command suggestions (completion, help ...)


::: tip
In interactive terminal (zsh &gt; 5.0 or bash), Can use Tab to get completion information
:::

::: tip The `___X_CMD_ADVISE_DISABLE` variable being set to 1 will disable the advise command completion feature.
The `___X_CMD_ADVISE_WITHOUT_DESC` variable is set to 1 to control not displaying the description information during autocompletion

The `___X_CMD_LANG` variable can control the language displayed in autocompletion (zh or en)
:::

::: tip
When the `___X_CMD_ADVISE_ACTIVATION_ON_NON_POSIX_SHELL` variable is set to 1, setting up x-cmd in a NON-POSIX SHELL environment (elv, fish, nu, onsh, tcsh) triggers the activation of advise injection.
:::


## Examples

Example: view advise specification (AI quick start)

```sh
x advise spec
```

Example: list loaded advise jso files

```sh
x advise ls
```

Example: view advise jso content for tldr

```sh
x advise cat tldr
```

Example: load completion config for a command

```sh
x advise init tldr tldr/advise.jso
```

Example: update all completion packages

```sh
x advise man update all
```

Example: use Carapace as external completion tool

```sh
x advise addon use carapace
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x advise ls](/mod/advise/ls.md) | Show all available advise jso file |
| [x advise rm](/mod/advise/rm.md) | Delete the specified advised jso file that has been loaded, empty will delete all by default |
| [x advise which](/mod/advise/which.md) | Returns the path corresponding to the loaded advise jso file |
| [x advise cat](/mod/advise/cat.md) | Displays the specified advise jso file. |
| [x advise init](/mod/advise/init.md) | Use the advise jso file to load command completion |
| [x advise addon](/mod/advise/addon.md) | Choose whether to use external tools for command completion |
| [x advise spec](/mod/advise/spec.md) | Show the advise spec documentation |
| [x advise man](/mod/advise/man.md) | Manage x-cmd/advise and bash/zsh-completion advise jso files |
| [x advise autoload](/mod/advise/autoload.md) | Manage the auto-load mode for x-cmd command completions |
