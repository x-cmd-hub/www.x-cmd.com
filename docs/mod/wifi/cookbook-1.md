---
url: /mod/wifi/cookbook-1.md
---

# Not just viewing WiFi info — scan, connect, and manage saved networks

WiFi commands on macOS are long and hard to remember — `networksetup` needs a long string of parameters just to scan, and `airport` requires digging up its path first. Doing on-site ops or helping someone troubleshoot network issues? You'll never remember these commands.

`x wifi` doesn't just view info — it scans, connects, and manages saved networks. Signal strength is color-coded, so you don't have to guess which one's stronger.

## Quick Start

```bash
x wifi                        # adapter info + available networks
```

![x wifi](/image/mod/wifi.1_1.webp)

Subcommands organized by purpose:

- **`x wifi`**: adapter info + available networks, quick overview of the current WiFi environment
- **`x wifi scan`**: sweep nearby APs, signal strength color-coded
- **`x wifi connect SSID password`**: connect to WiFi directly
- **`x wifi prefer ls`**: list all saved networks

## FAQ

### Q: Many SSIDs show `<redacted>` in scan results?

This is a macOS privacy restriction. Starting from macOS 10.15, apps without Location Services enabled can't access WiFi SSIDs. Fix: go to System Settings → Privacy & Security → Location Services, and enable Location Services for your terminal app (Terminal, iTerm2, etc.).

### Q: What's the difference between stat and scan?

- **`x wifi stat`**: shows all available networks (current connection + scanned), with the current connection marked by `*` in the CUR column, plus adapter type and status info
- **`x wifi scan`**: only scans nearby networks, with an extra SAVED column marking known/preferred networks
- In short: stat focuses on "what am I connected to", scan focuses on "what's around me"

### Q: How do I connect to an enterprise network (EAP / 802.1X)?

`x wifi connect` currently only supports WPA/WPA2 Personal (standard password authentication). It does not support enterprise-grade EAP/802.1X authentication (such as PEAP, EAP-TLS, EAP-TTLS, etc.).
