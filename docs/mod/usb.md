---
url: /mod/usb.md
---
# x usb

USB tool: three modes (x usb, x usb info, x usb ls), cross-platform, TTY color support


::: tip USB tool with three modes:
- "x usb" (default = sum): detailed device info + compact device table
- "x usb info": detailed USB device info in key:value format

  (name, vendor, serial, speed, product ID, vendor ID, device version, location)
- "x usb ls": compact device table (DEVICE, VENDOR, SPEED, SERIAL)

Cross-platform (macOS/Linux) with TTY color support.

Speed shows human-readable labels: 12M (USB 1.1), 480M (USB 2.0),

5G (USB 3.0), 10G (USB 3.1/3.2).
:::


## Examples

Example: Display full USB overview (info + ls table)

```sh
x usb
```

Example: Show USB device details only

```sh
x usb info
```

Example: List USB devices in compact table

```sh
x usb ls
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x usb sum](/mod/usb/sum.md) | Show full USB overview (equivalent to x usb). |
| [x usb info](/mod/usb/info.md) | Show detailed USB device info in key:value format. |
| [x usb ls](/mod/usb/ls.md) | Show compact USB device table. |
