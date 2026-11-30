---
url: /mod/hw.md
---
# x hw

Hardware peripherals tool with three modes: x hw (default = sum), x hw info, x hw ls, x hw --fresh. Cross-platform (macOS/Linux) with TTY color support.

## Examples

Example: Display full peripheral overview (peripherals + network)

```sh
x hw
```

Example: Show detailed peripheral info

```sh
x hw info
```

Example: List all peripherals in compact table

```sh
x hw ls
```

Example: Force refresh cache and show overview

```sh
x hw --fresh
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x hw sum](/mod/hw/sum.md) | Default subcommand (same as running bare x hw). Shows peripheral overview table then network interface table. |
| [x hw info](/mod/hw/info.md) | Show detailed peripheral info in key:value format. Sections: Bluetooth, Audio, Camera, Card Reader, Battery, Thunderbolt, HID. |
| [x hw ls](/mod/hw/ls.md) | Show compact device table with columns: TYPE, DEVICE, DETAIL. |
