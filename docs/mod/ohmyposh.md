---
url: /mod/ohmyposh.md
---
# x ohmyposh

Oh-my-posh is a cross platform tool to render your prompt.

It can use the same configuration everywhere to offer a consistent experience, regardless of where you are.

For a detailed guide on getting started, have a look at the docs at https://ohmyposh.dev



The ohmyposh module is a powerful enhancement for oh-my-posh, designed to make theme customization a breeze. It lets you download theme resource packs, simplifying the process of switching between different looks.

This module also includes a handy theme preview feature, allowing you to directly preview various themes right in your command line. This makes choosing and changing themes a much smoother experience.


::: tip
This module's try/untry feature is currently only compatible with bash and zsh environments.
:::

::: tip
Using the ohmyposh module's theme will override the current environment's POSH_THEME variable
:::

::: tip
1_shell theme is incompatible with xonsh. For details, please check github.com/JanDeDobbeleer/oh-my-posh/issues/6282.
:::


## Examples

Invoke the command `x ohmyposh fz` to interactively preview the oh-my-posh theme

```sh
x ohmyposh
```

Use the montys theme globally

```sh
x ohmyposh use montys
```

Use a custom configuration theme globally

```sh
x ohmyposh use <custom file path>
```

Cancel the theme that is currently used globally

```sh
x ohmyposh unuse
```

Try to use the agnoster theme in this current Shell

```sh
x ohmyposh try agnoster
```

View the currently used theme settings

```sh
x ohmyposh current
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x ohmyposh ls](/mod/ohmyposh/ls.md) | List all theme |
| [x ohmyposh fz](/mod/ohmyposh/fz.md) | An interactive list showcasing previews of all the themes |
| [x ohmyposh which](/mod/ohmyposh/which.md) | Retrieve the configuration file path for the specified theme |
| [x ohmyposh update](/mod/ohmyposh/update.md) | Update all theme configuration and preview files |
| [x ohmyposh use](/mod/ohmyposh/use.md) | Apply the specified theme globally |
| [x ohmyposh unuse](/mod/ohmyposh/unuse.md) | Use the specified theme globally |
| [x ohmyposh try](/mod/ohmyposh/try.md) | In this current Shell, attempt to use the specified theme |
| [x ohmyposh untry](/mod/ohmyposh/untry.md) | Cancel the theme that the current Shell is trying to use |
| [x ohmyposh current](/mod/ohmyposh/current.md) | Display the currently used prompt theme |
| [x ohmyposh feature](/mod/ohmyposh/feature.md) | Manage features of the current theme |
| [x ohmyposh --](/mod/ohmyposh/--.md) | Use the native commands of oh-my-posh |
