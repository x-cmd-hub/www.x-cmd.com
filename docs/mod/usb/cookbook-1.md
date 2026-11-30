---
url: /mod/usb/cookbook-1.md
---

# USB device speeds at a glance, no more mental math for 2.0 vs 3.0

Checking USB devices on macOS — `ioreg` output is basically unreadable. `lsusb` is better but shows speeds as raw values. You see `480000000` and have to figure out that's USB 2.0's 480Mbps yourself. Mental math just to know what speed a device is running at.

`x usb` labels speeds directly as 12M, 480M, 5G, 10G — the answer at a glance.

## Quick Start

```bash
x usb          # detailed info + compact table (equivalent to x usb sum)
```

![x usb](/image/mod/usb.1_1.webp)

Three output modes:

- **`x usb`** (i.e. **`x usb sum`**): detailed info + compact table together, no switching back and forth
- **`x usb info`**: detailed info only, including vendor, product name, protocol version, etc.
- **`x usb ls`**: compact table only — device name, vendor, speed, serial

## FAQ

### Q: Why do some devices show no speed?

Internal bus devices (like MacBook trackpad, camera, Bluetooth module) use internal USB connections that may not report standard USB speeds. These devices might not show a speed value in the list — that's normal. If you only care about external drive or hub speeds, just ignore these internal devices.

### Q: What do 12M, 480M, 5G, 10G correspond to?

These are human-readable speed labels: **12M** = USB 1.x/2.0 Full Speed (12 Mbps), **480M** = USB 2.0 Hi-Speed (480 Mbps), **5G** = USB 3.0/3.1 Gen 1 (5 Gbps), **10G** = USB 3.1 Gen 2/3.2 (10 Gbps). No need to memorize USB version numbers — just look at the speed.
