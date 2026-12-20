---
url: /mod/wifi.md
---
# x wifi

WiFi tool: multiple modes (x wifi, x wifi info, x wifi stat, x wifi scan, x wifi connect, ...), cross-platform, TTY color support


::: tip WiFi tool with multiple modes:
- "x wifi" (default = sum): interface hardware info + all available networks table
- "x wifi info": WiFi adapter hardware info (card type, MAC, firmware, PHY modes)
- "x wifi stat": compact table of all available networks (current + scanned),

  current network marked with *, like "x disk stat"
- "x wifi scan": scan nearby networks with SAVED column showing known networks
- "x wifi connect": connect to a WiFi network
- "x wifi enable/disable": turn WiFi on/off
- "x wifi prefer": manage saved/preferred networks

Cross-platform (macOS/Linux/Windows) with TTY color support.
:::


## Examples

Example: Display full WiFi overview (info + networks table)

```sh
x wifi
```

Example: Force cache refresh, re-fetch WiFi info

```sh
x wifi info --fresh
```

Example: Show all available networks table

```sh
x wifi stat
```

Example: Scan nearby WiFi networks

```sh
x wifi scan
```

Example: Connect to a secured network

```sh
x wifi connect MyNetwork mypassword
```

Example: List saved networks

```sh
x wifi prefer ls
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x wifi sum](/mod/wifi/sum.md) | Display full WiFi overview (same as running bare "x wifi"). |
| [x wifi info](/mod/wifi/info.md) | WiFi adapter hardware info. Use --simple for interface/card/MAC/status only. |
| [x wifi stat](/mod/wifi/stat.md) | Compact table of all available networks. Signal colored: green/cyan/yellow/red. |
| [x wifi scan](/mod/wifi/scan.md) | Scan nearby networks. Shows SSID, PHY, channel, security, SAVED (*=known), signal. |
| [x wifi connect](/mod/wifi/connect.md) | Connect to WiFi by SSID. Provide password for secured networks. |
| [x wifi enable](/mod/wifi/enable.md) | Turn WiFi on. |
| [x wifi disable](/mod/wifi/disable.md) | Turn WiFi off. |
| [x wifi prefer](/mod/wifi/prefer.md) | Manage saved networks. ls: list, forget &lt;SSID&gt;: remove. |
