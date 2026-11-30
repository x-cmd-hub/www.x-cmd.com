---
url: /mod/display/cookbook-1.md
---

# Multiple monitors confusing you? x display lays them out in one table

With multiple monitors plugged in, figuring out which is which, what resolution, and what port it's connected through means digging through system settings — clicking around for ages. Debugging display issues is even worse — macOS has no direct command to check real-time brightness per screen.

`x display` lays it all out in one table.

## Quick Start

```bash
x display          # detailed info + compact table
```

![x display](/image/mod/display.1_1.webp)

Two modes to switch between:

- **`x display`**: detailed info and compact table together, the most comprehensive
- **`x display ls`**: compact table only — resolution, refresh rate, connection type, main display marker
- **`x display stat`**: real-time brightness per screen

## FAQ

### Q: Why does info show a different resolution than what I see?

macOS Retina displays have two concepts: "logical resolution" and "physical pixel resolution". System Settings shows the logical resolution (e.g. 2560x1440), while `x display info` also shows the pixel resolution (e.g. 5120x2880). The two have a 2x relationship — it's not a display error.

### Q: Brightness is missing for a screen in stat?

`x display stat` gets brightness via the CoreDisplay API (macOS) or xrandr (Linux). Some external monitors don't support brightness queries (especially older HDMI models), so brightness values will be missing for those screens. See the "DDC/CI and brightness control" section above for details.

### Q: What connection types are there?

`x display` shows the monitor's connection type. Common types include: **HDMI**, **USB-C / DisplayPort** (USB-C Alt Mode), **Thunderbolt**. The exact type shown depends on the actual connection between the monitor and cable, fetched via `system_profiler` on macOS.

### Q: New monitor doesn't show up in ls after hot-plugging?

Display data is cached. After hot-plugging, use the `--fresh` flag to force a refresh:

```bash
x display ls --fresh       # re-detect all displays
```
