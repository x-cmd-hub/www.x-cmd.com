---
url: /start/font.md
---

# How to Install Fonts on Different Platforms

Many modern terminal tools and UI beautification solutions rely on additional font packages to correctly display icons, symbols, or decorative characters. Common use cases include:

- **Enhanced file listing display**: Tools like `lsd` improve readability with file type icons
- **Beautified terminal prompts**: Tools like [starship](/mod/starship.md), [ohmyposh](/mod/ohmyposh.md), and [x theme](/mod/theme.md) rely on fonts to display Git status, small icons, and other decorative information

These tools typically use patched fonts from the [Nerd Fonts](https://www.nerdfonts.com/) project. Nerd Fonts include patched versions of popular fonts (like FiraCode, Hack, JetBrains Mono, etc.) that integrate Powerline symbols and thousands of icons.

::::ol
:::li Download and Install Fonts
Use the `x font` module to find and download fonts:

```bash
# Enable fzf interactive TUI to select and download fonts
x font i

# Download a specific font directly
x font install nerd/FiraCode
```

> For more details about the `x font` module, refer to the [dedicated documentation](/mod/font/cookbook-1.md).
:::

:::li Configure Terminal Font
After installing fonts to the system, you need to manually configure the terminal emulator to use them.

**Windows Terminal**
1. Open Terminal Settings --> Select "Defaults" --> Click "Appearance" --> Choose your preferred font in the Font face field --> Click "Save"
   ![terminal_font.win](/image/start/terminal_font.win.1.webp)
2. Alternatively, open the terminal's `settings.json` and set `font.face` to the desired font name:
   ```json
   "profiles": {
      "defaults": {
         "font": {
            "face": "FiraCode Nerd Font Mono"
         }
      }
   }
   ```

After configuration, restart the terminal to ensure the font takes effect.

**macOS Terminal**
1. Open Terminal Settings --> Select "Profile" --> Click "Change" font --> Choose your preferred font in the Font field
   ![terminal_font.darwin](/image/start/terminal_font.darwin.1.webp)

After configuration, restart the terminal to ensure the font takes effect.

If icons still don't display correctly, verify that the font name is correctly set in the terminal, or try switching to a different Nerd Font variant.
:::
::::

## FAQ

:::details How to configure fonts for other terminal emulators and code editors? {open}

For configuration methods for more terminal emulators and code editors, refer to the [dedicated documentation](/mod/font/cookbook-2.md).
:::
