---
url: /mod/gpu/cookbook-1.md
---

# Checking GPU load on macOS, no more switching back and forth

Checking GPU load on macOS is surprisingly hard — System Report only has hardware info, and Activity Monitor doesn't show GPU utilization. When running models or debugging graphics, you often want to know if the GPU is actually doing anything, but there's no single place to see both hardware info and current load.

`x gpu` combines hardware info and real-time load in one command.

## Quick Start

```bash
x gpu          # hardware info + real-time load
```

![x gpu](/image/mod/gpu.1_1.webp)

Subcommands for different needs:

- **`x gpu`**: hardware info + real-time load in one view, the most comprehensive
- **`x gpu info`**: hardware info only — GPU model, core count, Metal version and other static fields
- **`x gpu stat`**: real-time load only — GPU utilization and memory usage

## FAQ

### Q: What metrics does GPU utilization include?

`x gpu stat` outputs three dimensions of utilization: **GPU utilization** (overall compute load), **Renderer utilization** (render pipeline load), and **Tiler utilization** (vertex processing load). You need all three to fully assess GPU activity — looking at just one can be misleading.

### Q: Why does info show display information?

macOS's `system_profiler SPDisplaysDataType` reports GPU and display info together. `x gpu info` preserves this, making it easy to evaluate the machine's full graphics capability in one command — GPU specs, Metal capabilities, and connected displays.

### Q: How do Metal capability fields relate to actual performance?

`raytracing: True` means the hardware supports ray tracing acceleration, but actual performance depends on the GPU model — M1 ray tracing performance is far below M3. These fields are better used to **determine feature availability** (can it run) rather than evaluate performance (how fast). For performance assessment, use `x gpu stat` real-time utilization.

### Q: Why can't I read utilization data for NVIDIA GPUs on Linux?

`x gpu stat` reads `gpu_busy_percent` and `mem_busy_percent` from `/sys/class/drm/card*/device/` on Linux, with zero dependencies. However, NVIDIA's proprietary driver (`nvidia` kernel module) **does not expose full utilization data through the DRM subsystem** — `/sys/class/drm/` may not have corresponding entries or data may be empty.

### Q: What's the difference between integrated and discrete GPU data on dual-GPU laptops?

Linux laptops commonly have an integrated GPU (Intel/AMD) + discrete GPU (NVIDIA) configuration. `x gpu` lists all GPU devices under `/sys/class/drm/`, but note:

- Integrated GPU utilization data is typically complete and available
- Discrete GPU utilization data depends on the driver type
- After switching the active GPU (e.g. using `prime-run` or `optimus-manager`), use `x gpu info --fresh` to force refresh the cache
