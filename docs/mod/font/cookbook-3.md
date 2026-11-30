---
url: /mod/font/cookbook-3.md
---

# Fonts in System Package Managers

At times, installing x-cmd might not be convenient; however, users can still install fonts on the target host using its native package manager.

## brew -- Applicable to macOS, Linux (via Linuxbrew)

Brew font packages typically begin with `font-` and are usually located within the `homebrew/cask-fonts` Cask repository.

**Searching for Fonts**

To search for all available font packages, you can use:

```bash
brew search font-
```

Alternatively, if you know part of the font name, such as `fira-code`:

```bash
brew search font-fira-code
```

**Installing Fonts**

To install Fira Code Nerd Font:

```bash
brew install font-fira-code-nerd-font
```

To install Noto Sans CJK:

```bash
brew install font-noto-sans-cjk
```

To install Hack Nerd Font:

```bash
brew install font-hack-nerd-font
```

## apt -- Applicable to Debian, Ubuntu, Kali, and similar distributions

`apt` is the package manager for Debian and its derivative distributions (such as Ubuntu, Kali Linux, and Mint). Font packages typically begin with `fonts-`.

**Updating Package Lists**

Before searching and installing, it is recommended to update your local package list:

```bash
sudo apt update
```

**Searching for Fonts**

To search for fonts, use the `apt search` command. For example, to search for all font packages:

```bash
apt search fonts-
```

To search for specific fonts, such as `fira` or `noto`:

```bash
apt search fonts-fira
apt search fonts-noto
```

**Installing Fonts**

To install Fira Code font:

```bash
sudo apt install fonts-firacode
```

To install Noto CJK font (which includes Chinese, Japanese, and Korean characters):

```bash
sudo apt install fonts-noto-cjk
```

To install Powerline fonts (commonly used for terminal customization):

```bash
sudo apt install fonts-powerline
```

**Nerd Fonts Considerations**

The official Debian/Ubuntu repositories may not directly provide all the latest Nerd Fonts. You might need to:
1.  Install base fonts like `fonts-hack-ttf` or `fonts-fira-code`, then manually download the patched Nerd Font versions.
2.  Add a third-party PPA (Personal Package Archive), such as `ppa:rael-gc/ubuntu-fonts` (please verify its security independently).
3.  Download directly from the Nerd Fonts GitHub repository and install manually (recommended approach, offering the most flexibility).

## apk -- Applicable to Alpine Linux

`apk` is the package manager for Alpine Linux, known for its lightweight nature and security.

**Updating Package Lists**

Before searching and installing, it is recommended to update your local package list:

```bash
sudo apk update
```

**Searching for Fonts**

To search for fonts, use the `apk search` command. For example:

```bash
apk search font-
```

To search for specific fonts, such as `noto`:

```bash
apk search font-noto
```

**Installing Fonts**

To install Noto font:

```bash
sudo apk add font-noto
```

To install Fira Code font (if available):

```bash
sudo apk add font-fira-code
```

**Nerd Fonts Considerations**

Alpine Linux's official repositories offer fewer Nerd Fonts directly. Typically, you will need to:
1.  Manually download Nerd Fonts and place them in directories like `/usr/share/fonts/TTF/` or `/usr/local/share/fonts/`.
2.  Run `fc-cache -fv` to update the font cache.

## pacman -- Applicable to Arch Linux, Manjaro, EndeavourOS, and similar distributions

`pacman` is the package manager for Arch Linux and its derivative distributions (such as Manjaro).

**Updating Package Lists**

Before searching and installing, it is recommended to synchronize your local package database:

```bash
sudo pacman -Sy
```

**Searching for Fonts**

To search for fonts, use the `pacman -Ss` command. For example:

```bash
pacman -Ss font
```

To search for Nerd Fonts:

```bash
pacman -Ss nerd-font
```

**Installing Fonts**

To install Fira Code font:

```bash
sudo pacman -S ttf-fira-code
```

To install Noto CJK font:

```bash
sudo pacman -S noto-fonts-cjk
```

To install common Nerd Fonts (e.g., Hack Nerd Font):

```bash
sudo pacman -S ttf-hack-nerd
```

To install Nerd Fonts Symbols (if a separate symbols font is needed):

```bash
sudo pacman -S ttf-nerd-fonts-symbols
```

**AUR (Arch User Repository) Considerations**

Many of the latest or less common Nerd Fonts may not be found in the official repositories but can be located in the AUR (Arch User Repository). Installing AUR packages typically requires an AUR helper (such as `yay` or `paru`).

For example, to install Fira Code Nerd Font using `yay`:

```bash
yay -S ttf-fira-code-nerd
```

## scoop -- Applicable to Windows

`scoop` is a command-line installer for Windows, similar to Homebrew on macOS. It organizes software packages through "buckets."

**Installing Scoop (if not already installed)**

Run the following in PowerShell:

```powershell
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser # Only needs to be run once
irm get.scoop.sh | iex
```

**Adding Font Buckets**

Scoop's fonts are typically found in buckets like `nerd-fonts` or `extras`. You must first add these buckets:

```powershell
scoop bucket add nerd-fonts
scoop bucket add extras
```

**Searching for Fonts**

To search for fonts, use the `scoop search` command. For example:

```powershell
scoop search font
```

To search for Nerd Fonts:

```powershell
scoop search nerd-font
```

**Installing Fonts**

To install Fira Code Nerd Font:

```powershell
scoop install fira-code-nerd-font
```

To install Hack Nerd Font:

```powershell
scoop install hack-nerd-font
```

To install Noto Fonts (potentially found in the `extras` bucket):

```powershell
scoop install noto-fonts
```

**Tips**

*   Fonts installed via `scoop` are typically registered automatically in the Windows font directory.
*   After installation, you may need to restart your terminal or applications for the newly installed fonts to appear.
*   `scoop` provides a very convenient way to manage fonts on Windows, especially Nerd Fonts.
