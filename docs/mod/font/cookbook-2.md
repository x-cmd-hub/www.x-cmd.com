---
url: /mod/font/cookbook-2.md
---

# A Crucial Step After Font Installation: Configuring Terminal Emulators and Editors

**Important Note:** Merely installing a font onto your system (for example, using the `x font install` command) does not automatically mean your terminal emulator or code editor will use it! You must manually configure these applications to instruct them to use your newly installed font, especially for fonts like Nerd Font which include special symbols.

Below are examples of configuration methods for common terminal emulators and code editors:

## VS Code Integrated Terminal

1.  Navigate to Settings in the bottom-left corner.
2.  In the search bar, type `terminal.integrated.fontFamily`.
3.  Set its value to the name of your installed Nerd Font, for example, `"FriaCode Nerd Font"`.
4.  Next, search for `terminal.integrated.fontLigatures` and check this option to enable font ligatures (if supported by the font).

or add a JSON configuration item

```json{2}
{
  "terminal.integrated.fontFamily": "FiraCode Nerd Font"
}
```

## Windows Terminal (Windows)

1.  Open Terminal settings using the shortcut <kbd>Ctrl</kbd> + <kbd>,</kbd>.
2.  Select 'Defaults' --> Click to modify 'Appearance' --> Choose your desired font under the 'Font face' section --> Click 'Save'.
    ![terminal_font.win](/image/start/terminal_font.win.1.webp)
2.  Alternatively, in the left navigation bar, select the `Profile` you wish to configure (e.g., `PowerShell`, `CMD`, `WSL`).
3.  Or, access and edit the `settings.json` file via the "Open JSON File" button in the bottom-left of the `Settings` interface:
    ```json{4-6}
    {
      "profiles": {
        "defaults": {
          "font": {
              "face": "FiraCode Nerd Font Mono"
          }
        }
      }
    }
    ```

## iTerm2 (macOS)

1.  Open Terminal settings using the shortcut <kbd>⌘</kbd> + <kbd>,</kbd>.
2.  Navigate to `Profiles` -> `Text`.
3.  In the `Font` section, search for and select the font.
4.  Choose your installed Nerd Font from the list, for example, `Fira Code Nerd Font`.
5.  If the font supports ligatures (e.g., Fira Code), check `Use ligatures` to enable them.

![iTerm2-SetupFont](/image/mod/font.2_1.webp)

## Terminal.app (macOS)

1.  Open Terminal settings using the shortcut <kbd>⌘</kbd> + <kbd>,</kbd>.
2.  Select 'Profiles' --> Click 'Change...' for Font --> Choose your desired font under the 'Font face' section.
    ![Terminal.app-SetupFont](/image/start/terminal_font.darwin.1.webp)

## Warp (Cross-platform)

1. Click the avatar in the top-right corner -> Select 'Settings'.
2. Search for the 'font' setting -> Select the corresponding font.

![Warp-SetupFont](/image/mod/font.2_2.webp)

## Alacritty (Cross-platform)

1.  Edit your `alacritty.yml` configuration file (typically located at `~/.config/alacritty/alacritty.yml`).
2.  Locate the `font` section and modify the `family` for `normal`, `bold`, and `italic` to the name of your installed Nerd Font.
    ```yaml
    font:
      normal:
        family: FriaCode Nerd Font # Replace with the name of your installed font
        style: Regular
      bold:
        family: FriaCode Nerd Font
        style: Bold
      italic:
        family: FriaCode Nerd Font
        style: Italic
      size: 14.0 # Font size, adjustable as needed
    ```

## Kitty (Cross-platform)

1.  Edit your `kitty.conf` configuration file (typically located at `~/.config/kitty/kitty.conf`).
2.  Add or modify the following lines:

    ```properties
    font_family         FriaCode Nerd Font # Replace with the name of your installed font
    bold_font           auto
    italic_font         auto
    font_size           14.0 # Font size, adjustable as needed
    disable_ligatures   never # Enable ligatures
    ```

## Ghostty (Cross-platform)

Edit your `config` configuration file (typically located at `~/.config/ghostty/config`)

```properties{1}
font-family = FriaCode Nerd Font
font-style = Medium
font-size = 18
```

## GNOME Terminal (Linux)

1.  Open `GNOME Terminal` -> Right-click or select from the navigation -> `Preferences`.
2.  Select the `Profile` you wish to configure.
3.  Under the `Text` tab, check `Custom font`.
4.  Click the font selection button, then choose your installed Nerd Font.

## Konsole (Linux)

1. In the navigation bar, select 'Settings' to open the settings.
2. In `Profiles`, click 'New' or 'Edit' for the target `Profile`.
3. After entering the configuration, select 'Appearance' -> Click Font 'Choose...', then choose your installed Nerd Font.

## Termux (Android)

1. Rename the target font file and move it to `~/.termux/font.ttf`.
2. Run the `termux-reload-settings` command to apply the changes.

:::tip
After downloading font resources with the `font` module, it will detect if it's a Termux environment and enter a single-font interactive selection mode. Pressing <kbd>Enter</kbd> after selecting will automatically perform the above operations to enable the font.

```sh
x font
```
:::

## Verifying Font Activation

After configuration is complete, be sure to **restart** your terminal emulator or code editor. Then, you can try the following methods to verify if the font is displayed correctly:

*   **Display Powerline/Oh My Posh/Starship Symbols:** If you use these tools, observe whether your prompt displays the correct arrows, branches, locks, and other special symbols. This is the most direct way to verify if the Nerd Font icon character set is active.
*   **Display File Type Icons:** Use the `x yazi` or `x eza -l --icons` command. If your file manager or theme (such as `lsd` or `eza` with Nerd Font) supports it, file and folder icons will be displayed.
*   **Display Emoji:** Try typing some Emoji characters in the terminal (e.g., `😀🚀✨`) to see if they display correctly in color.
*   **Code Ligatures:** If you have installed a font that supports ligatures (such as Fira Code), type `->`, `=>`, `!=`, `===`, etc., in the terminal or VS Code to see if they merge into a more aesthetic single symbol.

If all the above verification steps are successful, congratulations! Your new font has been successfully activated in your terminal and editor!
