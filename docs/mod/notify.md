---
url: /mod/notify.md
---
# x notify

Send cross-platform desktop notifications using the OS-native backend (macOS, Linux, Windows / WSL)


::: tip
Backend dependencies: osascript on macOS, notify-send (libnotify) on Linux, PowerShell on Windows / WSL.
:::

::: tip
Quotes and backslashes in msg and title are auto-escaped per platform.
:::

::: tip
macOS `display notification` does not support custom icons; --icon is ignored on macOS.
:::


## Examples

Example: Send a notification with the default title

```sh
x notify "build finished"
```

Example: Use a custom notification title

```sh
x notify --title "Build" "build finished"
```

Example: Use a custom icon on Linux/Windows

```sh
x notify --icon /usr/share/icons/Adwaita/symbolic/status/dialog-warning.svg "task done"
```

## Usage

```sh
x notify <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Notification message |
