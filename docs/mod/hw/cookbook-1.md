---
url: /mod/hw/cookbook-1.md
---

# SSH into an unfamiliar machine, one command reveals all peripherals

SSH into an unfamiliar machine and want to know what peripherals it has — Bluetooth, camera, battery, Thunderbolt... checking them one by one is tedious. system_profiler dumps a wall of text, and the useful bits are buried in there.

`x hw` pulls everything at once: overview table plus network interfaces, so you can quickly get a read on a machine's hardware. Plugged in something new and not sure if it's recognized? Run `x hw ls` and check.

## Quick Start

```bash
x hw          # peripheral overview + network interfaces
```

![x hw](/image/mod/hw.1_1.webp)

`x hw` provides three output modes for different needs:

- **Default mode**: peripheral overview table + network interface list, for a quick scan of the machine's hardware
- **`x hw info`**: detailed peripheral info in key:value format, when you need specific parameters
- **`x hw ls`**: compact table with device names and key info, for confirming whether a device is recognized

## FAQ

### Q: Is the data real-time?

Not entirely. `system_profiler` data is cached for 1 day, while HID devices (keyboard, mouse, trackpad) are fetched in real-time via `ioreg`. If you need the latest data, use `x hw --fresh` to force a refresh.

### Q: Why do Linux and macOS show different peripherals?

The two platforms use different data sources. macOS fetches via `system_profiler` and `ioreg`, while Linux uses `/sys/class`, `bluetoothctl`, `pactl`, `ip link`, and other interfaces. The peripheral types and fields supported vary across platforms — this is determined by the underlying interfaces.
