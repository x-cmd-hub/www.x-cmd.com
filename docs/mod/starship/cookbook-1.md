---
url: /mod/starship/cookbook-1.md
---

# x starship - Beautify Your Terminal

## Interactive Terminal Theme Preview

`x starship` is an enhanced module designed for [starship](https://starship.rs). Simply execute the following command to open an interactive APP to preview multiple terminal themes.

```sh
x starship
```

![x starship](/image/mod/starship.1_1.webp)

::: tip
In the interactive APP, the left side shows theme names, and the right side shows theme effect styles. After selecting with Enter, you can choose to use the specified terminal theme
:::

## View Currently Used Theme

The following command can view the currently used terminal theme:

```sh
x starship current
```

![x starship current](/image/mod/starship.1_2.webp)

## Set Theme

The `x starship` module has multiple built-in terminal themes. You can use the `x starship ls` command to view all available themes.

If you want to change the terminal theme, you can use the `x starship use` command to apply a new theme in the global environment:

```sh
x starship use gruvbox-rainbow
x starship use pastel-powerline
```

## Use Different Themes in Different Environments

`x starship` supports specifying different themes for different terminal environments, making it easier for users to distinguish between environments.

```sh
# Set jetpack theme for VSCode terminal environment
x starship use --vscode jetpack

# Set pastel-powerline theme for Windows Terminal environment
x starship use --windows pastel-powerline
```

You can also set different themes for different Shell environments.

```sh
# Set 'pastel-powerline' theme for PowerShell environment
x starship use --shell powershell pastel-powerline

# Set 'jetpack' theme for Fish Shell environment
x starship use --shell fish jetpack
```

## Customize Terminal Theme

The `x starship` module supports user-customized terminal themes. Users can create their own terminal themes and apply them using the `x starship use` command.

```sh
x starship use /path/to/my-theme.json
```

::: info
x starship supports custom theme files in JSON format
:::

---
[More] For more information about the starship module, please visit x-cmd official website - x-cmd.com/mod/starship
