---
url: /mod/pb.md
---
# x pb

Universal clipboard utility for command line. Supports macOS (pbcopy/pbpaste),

Windows (clip/powershell), Linux (xclip/xsel/wl-copy), and Termux.

Auto-detects platform and uses OSC52 for SSH sessions.


::: tip
Supported: macOS(pbcopy), Windows(clip/PowerShell), Linux(xclip/xsel/wl-copy), Termux, SSH(OSC52)
:::


## Examples

Copy piped content to clipboard (default)

```sh
echo "hello" | x pb
```

Copy argument text to clipboard

```sh
x pb c hello world
```

Paste clipboard content

```sh
x pb p
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x pb c](/mod/pb/c.md) | Copy command line output to the clipboard |
| [x pb p](/mod/pb/p.md) | Paste the contents of the clipboard onto the command line |
