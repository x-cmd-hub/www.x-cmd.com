---
url: /mod/starship.md
---
# x starship

Starship is a minimal, blazing-fast, and infinitely customizable prompt for any shell!

For a detailed guide on getting started, have a look at the docs at https://starship.rs



The starship module is an enhanced module designed for Starship, allowing users to easily switch themes with a single command.

This module also includes a theme preview feature that lets users preview different themes directly in the command line, streamlining the process of selecting and changing themes.


::: tip
This module's try/untry feature is currently only compatible with bash and zsh environments.
:::

::: tip
Using the starship module's theme will override the current environment's STARSHIP_CONFIG variable
:::


## Examples

Invoke the command `x starship fz` to interactively preview the starship theme

```sh
x starship
```

Use the 'gruvbox-rainbow' theme globally

```sh
x starship use gruvbox-rainbow
```

Use a custom configuration theme globally

```sh
x starship use path/to/custom.toml
```

Cancel the theme that is currently used globally

```sh
x starship unuse
```

Try to use the 'pastel-powerline' theme in this current Shell

```sh
x starship try pastel-powerline
```

View the currently used theme settings

```sh
x starship current
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x starship ls](/mod/starship/ls.md) | List all theme |
| [x starship fz](/mod/starship/fz.md) | An interactive list showcasing previews of all the themes |
| [x starship which](/mod/starship/which.md) | Retrieve the configuration file path for the specified theme |
| [x starship update](/mod/starship/update.md) | Update all theme configuration and preview files |
| [x starship use](/mod/starship/use.md) | Apply the specified theme globally |
| [x starship unuse](/mod/starship/unuse.md) | Use the specified theme globally |
| [x starship try](/mod/starship/try.md) | In this current Shell, attempt to use the specified theme |
| [x starship untry](/mod/starship/untry.md) | Cancel the theme that the current Shell is trying to use |
| [x starship current](/mod/starship/current.md) | Display the currently used prompt theme |
| [x starship feature](/mod/starship/feature.md) | Manage features of the current theme |
| [x starship --](/mod/starship/--.md) | Use the native commands of starship |
