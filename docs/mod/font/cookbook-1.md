---
url: /mod/font/cookbook-1.md
---

# `x font` -- Font Installation and Terminal Beautification

We often receive questions in the background about why the terminal displays garbled text and how to have Powerline symbols or various programming icons. If you also have this problem, then the `x font` module is built for you.

The `x font` module is designed to provide a fast and convenient way to install [Nerd Fonts](https://www.nerdfonts.com/) and [Noto Fonts](https://fonts.google.com/noto). This module mainly solves the following core problems:

::::ul
:::li Automated Installation
Help users automatically identify and use `brew`, `apt`, or direct download methods to install fonts globally based on required scenarios
:::

:::li China Region Optimization
For users in China, we have optimized installation methods and download sources to avoid potential network issues, ensuring fonts can be downloaded and installed smoothly
:::

:::li Beautify Terminal
By installing Nerd Fonts containing a large number of icon glyphs, let your terminal, TUI software (such as Neovim, tmux, lazygit, etc.), and various prompts (such as Oh My Posh, Starship) correctly display various icons and symbols, saying goodbye to "tofu blocks" and garbled text
:::
::::

## Say Goodbye to Garbled Text, Embrace a Beautiful Terminal

In modern development environments, a beautiful and powerful terminal is key to improving efficiency and mood. Many popular terminal tools, plugins, and themes (such as Oh My Posh, Starship, Neovim plugins, Powerline, etc.) rely on specific fonts to display various icons, symbols, and ligatures. If your terminal font is not configured correctly, you may see:

::::ul
:::li Garbled text or "tofu blocks"
Unable to display specific characters, showing as boxes or question marks
:::

:::li Missing icons
Pretty icons in prompts or tools cannot be displayed
:::

:::li Poor typography
Code ligatures cannot take effect, affecting code reading experience
:::
::::

`x font` was born to solve these problems.

## What is Nerd Fonts?

![nerd-fonts](/image/mod/font.1_1.webp)

[Nerd Fonts](https://www.nerdfonts.com/) is a project that merges popular programming fonts (such as Fira Code, JetBrains Mono, Hack, Cascadia Code, etc.) with a large number of icon glyphs. These icon glyphs come from multiple popular icon libraries, including:

- **Font Awesome**
- **Devicons**
- **Octicons**
- **Powerline Symbols**
- **Material Design Icons**
- ...and more!

By installing Nerd Fonts, your terminal can display these rich icons, making your command-line interface more intuitive and beautiful.

## What is Noto Fonts?

[Noto Fonts](https://fonts.google.com/noto) is a series of fonts developed by Google, aiming to support all languages in the world and eliminate "tofu blocks" (the boxes that appear when fonts don't support certain characters). Among them, **Noto Color Emoji** font is crucial for correctly displaying full-color emoji in the terminal, especially when handling text containing Chinese, Japanese, Korean, and other characters.

## `x font` Command Details

The `x font` module aims to simplify the font installation process, letting you not worry about whether the underlying method is `brew` or `apt`, and without manually downloading and extracting.

### TLDR (Quick Start)

Enable `fzf` interactive TUI to select and download fonts

```sh
x font i
```

Considering terminal usage and icons and ligatures needed for beautifying common TUI software, we recommend using **Fira Code Nerd Font**.

```sh
x font install nerd/FiraCode
# Or
x font nerd installl FiraCode
```

### Core Subcommands

::::ul
:::li Install Font (`install` / `i`)
This is the most commonly used command in `x font`, used to install specified Nerd Font.
```bash
x font install nerd/<font_name>
# Examples:
x font i nerd/FiraCode         # Install Fira Code Nerd Font (recommended)
x font i nerd/CascadiaCode     # Install CaskaydiaCove Nerd Font
x font i nerd/JetbrainsMono    # Install JetBrains Mono Nerd Font
x font i nerd/CascadiaCode     # Install Cascadia Code Nerd Font
```
`x font` will automatically detect your operating system, select download sources, install to the corresponding system directory, and use `fc-cache` to refresh the font directory cache
:::

:::li List Nerd Fonts (`nerd ls`)
If you're not sure which Nerd Fonts are available for installation, you can use this command to view the supported list.
```bash
x font nerd
## Or
x font nerd ls
```
Executing this command will list all Nerd Fonts and enable `fzf` interactive TUI to preview font information and select fonts for download
:::

:::li Get Help (`-h` / `--help`)
When you forget commands or want to view more options, you can always use the help command.
```bash
x font -h
```
:::
::::

::: warning
After installing fonts to the system, you also need to apply the font to specific terminals and editors. Different editors have different configuration methods.
:::

## Note

After installing fonts to the system, <u>you also need to apply the font to specific terminals and editors</u>. Different editors have different configuration methods. We have collected some methods, please check [next chapter](/mod/font/cookbook-2.md).

## FAQ and Troubleshooting

::::ul
:::li Garbled text or "tofu blocks"
**Cause:** The most common reason is that the terminal emulator is not configured to use Nerd Fonts, or the installed font is not a Nerd Fonts version.
**Solution:** Ensure you have installed Nerd Fonts via `x font` and correctly configured your terminal emulator according to the above steps, selecting a font name ending with "Nerd Fonts".
:::

:::li Icons not displaying
**Cause:** Same as above, the terminal is not configured to use Nerd Fonts, or the tool you are using (such as Oh My Posh) has an icon set configured that doesn't fully match your installed Nerd Fonts.
**Solution:** Confirm terminal font configuration is correct. If problems persist, check your tool configuration to ensure the icon set it uses is included in your Nerd Fonts.
:::

:::li Network issues causing download failures
**Cause:** Although `x font` has optimized for China region networks, occasional network fluctuations may still be encountered.
**Solution:** Try re-running the `x font install` command. If the problem persists, check your network connection, or try manually downloading font files from the [Nerd Fonts official website](https://www.nerdfonts.com/font-downloads) and installing them.
:::
::::

## Recommended Fonts

::::ul
:::li Fira Code Nerd Font
**Reason for recommendation:** Excellent readability, beautiful ligatures features (such as `->` displaying as an arrow), extensive community support and adoption. It is the preferred programming font for many developers.
`x font nerd install FiraCode`
:::

:::li CaskaydiaCove Nerd Font
**Reason for recommendation:** [Cascadia Code](https://github.com/microsoft/cascadia-code) is a monospaced programming font designed by Microsoft specifically for developers, also the default font for Windows Terminal, with excellent readability and aesthetics. Caskaydia Cove is a repackaging by the Nerd Fonts project, additionally adding a large number of programming symbols and icons.
`x font nerd install CascadiaCode`
:::

:::li JetBrains Mono Nerd Font
**Reason for recommendation:** Designed specifically for developers, with unique glyph shapes and excellent readability, also supports ligatures, another very popular choice.
`x font nerd install JetbrainsMono`
:::

:::li NotoSansM Nerd Font
**Reason for recommendation:** Ensure your terminal can correctly display full-color emoji, avoiding black and white or missing emoji.
`x font nerd install Noto`
:::
::::

## Summary

The `x font` module greatly simplifies the installation process of Nerd Fonts and Noto Fonts, especially solving the pain point of network downloads for users in China. With simple commands, you can inject new vitality into your terminal, say goodbye to garbled text and missing icons, and enjoy a truly beautiful and efficient development environment.

From now on, make your terminal pleasing to the eye as well!
