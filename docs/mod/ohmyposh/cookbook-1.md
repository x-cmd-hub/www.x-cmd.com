---
url: /mod/ohmyposh/cookbook-1.md
---

# x ohmyposh - Beautify Your Terminal

## Interactive Preview of Terminal Themes

`x ohmyposh` is an enhanced module designed for [oh-my-posh](https://ohmyposh.dev). Just execute the following command to open an interactive app to preview multiple terminal themes.

```sh
x ohmyposh
```

![x ohmyposh](/image/mod/ohmyposh.1_1.webp)

::: tip
In the interactive app, the left side shows theme names and the right side shows theme effect styles. After the user selects and presses Enter, they can choose to use the specified terminal theme
:::

## View Currently Used Theme

The following command can view the currently used terminal theme:
```sh
x ohmyposh current
```

![x ohmyposh current](/image/mod/ohmyposh.1_2.webp)

## Set Theme

The `x ohmyposh` module has `120+` built-in terminal themes. You can use the `x ohmyposh ls` command to view all available themes.

If you want to change the terminal theme, you can use the `x ohmyposh use` command to apply a new theme in the global environment:

```sh
x ohmyposh use montys
x ohmyposh use half-life
```

## Use Different Themes in Different Environments

`x ohmyposh` supports specifying different terminal themes for different environments, making it convenient for users to distinguish between environments.

```sh
# Set to use half-life theme in VSCode terminal environment
x ohmyposh use --vscode half-life

# Set to use blueish theme in Windows Terminal environment
x ohmyposh use --windows blueish
```

You can also set different themes for different Shell environments.
```sh
# Set to use 'montys' theme in PowerShell environment
x ohmyposh use --shell powershell montys

# Set to use 'half-life' theme in Fish Shell environment
x ohmyposh use --shell fish half-life
```

## Customize Terminal Theme

The `x ohmyposh` module supports user-customized terminal themes. Users can create their own terminal themes and use the `x ohmyposh use` command to apply custom themes.

```sh
x ohmyposh use /path/to/my-theme.json
```

::: info
x ohmyposh supports JSON format custom theme files
:::

---
[More] To learn more about the ohmyposh module, please visit x-cmd official website - x-cmd.com/mod/ohmyposh
