---
url: /start/alacritty.md
---

# Alacritty - A Fast, Cross-Platform OpenGL Terminal Emulator

**Alacritty** is a terminal emulator built for performance, widely popular among developers for its **minimalist design, exceptional speed**, and **cross-platform compatibility**. Developed in Rust and using OpenGL for GPU-accelerated rendering, it maintains smooth scrolling and responsiveness even in text-intensive scenarios.

Unlike many terminals that integrate complex features like tabs, remote connections, and multi-pane layouts, Alacritty focuses on **doing one thing and doing it well**: providing a **fast, stable, and aesthetically pleasing terminal experience**. If you are a command-line enthusiast, system administrator, or programmer looking for a clean and highly efficient terminal tool, Alacritty is an ideal choice.

![alacritty.bat](/image/start/alacritty.bat.webp)

## Installation

Alacritty supports mainstream platforms. Users can choose from official prebuilt packages or build from source as needed.

::::ul
:::li Windows
Two installation methods are available:

- **[Installer (.msi)](https://github.com/alacritty/alacritty/releases)**: [Alacritty-v0.15.1-installer.msi](https://github.com/alacritty/alacritty/releases/download/v0.15.1/Alacritty-v0.15.1-installer.msi) — Click to install automatically and create a Start Menu shortcut
- **[Portable (.exe)](https://github.com/alacritty/alacritty/releases)**: [Alacritty-v0.15.1-portable.exe](https://github.com/alacritty/alacritty/releases/download/v0.15.1/Alacritty-v0.15.1-portable.exe) — Suitable for running from a USB drive or in environments without installation
:::

:::li Linux
Alacritty does not provide prebuilt packages for all distributions, but it can be easily built from source:

1. Install dependencies (using Ubuntu as an example):
   ```bash
   sudo apt install cmake pkg-config libfreetype6-dev libfontconfig1-dev libxcb-xfixes0-dev python3
   ```

2. Install Rust toolchain:
   ```bash
   curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
   rustup override set stable
   rustup update stable
   ```

3. Clone source and compile:
   ```bash
   git clone https://github.com/alacritty/alacritty.git
   cd alacritty
   cargo build --release
   ```

The compiled binary is located at `target/release/alacritty`.

👉 View complete installation instructions: [Linux Install Guide](https://github.com/alacritty/alacritty/blob/master/INSTALL.md)
:::

:::li macOS
Official `.dmg` package available: [Alacritty-v0.15.1.dmg](https://github.com/alacritty/alacritty/releases/download/v0.15.1/Alacritty-v0.15.1.dmg)

After downloading, double-click to open and drag **Alacritty** to the Applications folder to complete installation.

Or install via Homebrew:
```bash
brew install --cask alacritty
```
:::
::::

## Configuration

Alacritty uses TOML format for configuration files, which are clear, readable, and easy to modify. Users can freely adjust font styles, color schemes, key bindings, cursor styles, window behavior, and other details through the configuration file.

::::ul
:::li Configuration File Location
- Linux/macOS: `~/.config/alacritty/alacritty.toml`
- Windows: `%APPDATA%\alacritty\alacritty.toml`

If no configuration file is detected on first launch, Alacritty uses built-in defaults.
:::

:::li Font Configuration Example
Configure Alacritty to use `FiraCode Nerd Font` at size 14:

```toml
[font]
normal.family = "FiraCode Nerd Font"
size = 14.0
```

For more comprehensive configuration documentation, see: [Official Config Manual](https://alacritty.org/config-alacritty.html)
:::

:::li Using with X-CMD
After configuring the font, use the `x-cmd` `theme` module to switch theme styles with one command:

```bash
x theme --app
```

![alacritty.theme.1](/image/start/alacritty.theme.1.webp)

You can also use third-party beautification tools integrated with `x-cmd`, such as [Oh My Posh](/mod/ohmyposh.md) and [Starship](/mod/starship.md):

![alacritty.theme.2](/image/start/alacritty.theme.2.webp)
:::
::::

## Project Resources

- GitHub Repository: [github.com/alacritty/alacritty](https://github.com/alacritty/alacritty)
- Color Scheme Repository: [alacritty/alacritty-theme](https://github.com/alacritty/alacritty-theme)
