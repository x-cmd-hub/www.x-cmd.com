---
url: /mod/top.md
---
# x top

Display real-time process information with an enhanced interactive UI.

Automatically uses bottom (btm) for better visualization when available.

Falls back to system top command in non-TTY environments.


::: tip In interactive mode, bottom will be automatically downloaded. If you want to uninstall it, you can use the command 'x env gc bottom'.
For more information about bottom, please visit https://x-cmd.com/pkg/bottom
:::


## Examples

Example: Launch interactive process viewer with bottom

```sh
x top
```

Example: Explicitly launch bottom process viewer

```sh
x top btm
```

Example: Run system top command directly

```sh
x top --
```

Example: Launch bottom with basic mode

```sh
x top btm --basic
```

Example: Check if output is piped, fallback to system top

```sh
echo test | x top
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x top btm](/mod/top/btm.md) | Launch bottom process viewer |
| [x top --](/mod/top/--.md) | Run system top command directly |
