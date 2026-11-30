---
url: /start/terminal.md
---

# Supported Terminals

x-cmd is designed for cross-platform command-line environments. Its core features work independently of graphical components or specific terminal capabilities. As long as the terminal emulator supports the VT100 standard, you can use x-cmd's main commands without additional configuration.

::::ul
:::li No Dependencies for Basic Features
Whether using macOS's built-in Terminal.app, Linux tty, or Windows PowerShell, x-cmd runs its basic commands in all these environments.
:::

:::li Icon and Character Support
Certain modules or integrated third-party tools (like `x theme`, `lsd`, `starship`, etc.) use icons to enhance the user experience and depend on special fonts such as [Nerd Fonts](/start/font.md). If the terminal is not properly configured, icons may display as garbled characters or question marks.

Installing and enabling fonts with icon extensions ([font configuration](/start/font.md)) is recommended, especially for the following tools:
- **File listing tools**: Such as [lsd](/pkg/lsd.md), which uses icons to distinguish directories, files, and symbolic links
- **Terminal prompt themes**: Such as [x theme](/mod/theme.md), [starship](/mod/starship.md), [ohmyposh](/mod/ohmyposh.md)
:::

:::li Image Display Support
x-cmd is compatible with tools that can preview images directly in the terminal (such as [yazi](/pkg/yazi.md)). These tools rely on terminal support for the **Sixel graphics protocol** or similar graphic extensions.

Not all terminals currently support Sixel. Using a terminal with image display capabilities is recommended to enable such advanced features.
:::
::::

## Third-Party Terminals

Here are some popular third-party terminal emulators we have tested:

| Terminal  | Platform             | Sixel Image Support | Notes                                  |
|-----------|----------------------|---------------------|----------------------------------------|
| Alacritty | Linux, macOS, Windows| ❓ Unknown          | Fast and lightweight, but no image display |
| Ghostty   | Linux, macOS, Windows| ❓ Unknown          | Modern design, still in development    |
| Tabby     | Linux, macOS, Windows| ✅ Supported        | Cross-platform and visually appealing, image preview available |
| Terminus  | Linux, macOS, Windows| ❓ Unknown          | Electron-based, user-friendly interface |
| Kitty     | Linux, macOS         | ⚠️ Not Sixel, but supports images | Uses proprietary image protocol, not Sixel-compatible |

System-built-in terminals (like macOS Terminal.app or Linux distribution defaults) typically prioritize stability and may lack advanced features such as graphics display. Many users therefore choose more feature-rich third-party terminals.

We welcome all excellent terminal solutions, whether open-source, commercial, or proprietary. If you have recommendations to share, feel free to post them in [GitHub Discussion #224](https://github.com/x-cmd/x-cmd/discussions/224).

## FAQ

:::details What should Windows users do when encountering display compatibility issues? {open}

Windows Terminal may have display compatibility issues in certain scenarios (for example, when using tools like `tmux` or `fzf` in a `git-bash` environment). If you encounter such problems, consider using the third-party terminals recommended on this page that support Windows to work around the issue.
:::

When choosing a terminal, consider balancing functional requirements with personal preferences. x-cmd is committed to providing broad compatibility and continuously adapting to mainstream terminal trends.
