---
url: /mod/display.md
---
# x display

Display tool with four modes:
- "x display" (default = sum): detailed display info + compact display table
- "x display info": detailed display properties in key:value format

  (name, type, resolution, refresh rate, connection, serial, product/vendor ID)
- "x display ls": compact table (DISPLAY, TYPE, RESOLUTION, REFRESH, CONNECTION)
- "x display stat": real-time display status (brightness)

Cross-platform (macOS/Linux/Windows) with TTY color support.

Data sources:

  macOS — system_profiler SPDisplaysDataType (text + JSON)

  Linux — xrandr (with /sys/class/drm fallback)

  Windows — wmic Win32_DesktopMonitor

## Examples

Example: Display full display overview (info + ls table)

```sh
x display
```

Example: Show display details only

```sh
x display info
```

Example: Force cache refresh, re-fetch display info

```sh
x display info --fresh
```

Example: List displays in compact table

```sh
x display ls
```

Example: Show real-time brightness status

```sh
x display stat
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x display sum](/mod/display/sum.md) | Display full overview (equivalent to x display). |
| [x display info](/mod/display/info.md) | Show detailed display properties in key:value format. |
| [x display ls](/mod/display/ls.md) | Show compact display table. |
| [x display stat](/mod/display/stat.md) | Show real-time display status. |
