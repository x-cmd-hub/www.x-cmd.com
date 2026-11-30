---
url: /mod/cpu/cookbook-1.md
---

# No more digging through sysctl for CPU info

Scripts sometimes need CPU info for branching logic: how many cores, what architecture, P-core vs E-core counts. `sysctl -a | grep cpu` floods the terminal — the useful fields are buried in there, and you have to pick them out yourself.

`x cpu` lays out the key fields directly, and also shows real-time load down to per-core utilization.

## Quick Start

```bash
x cpu              # hardware info + real-time load
```

![x cpu](/image/mod/cpu.1_1.webp)

`x cpu` subcommands are organized by purpose:

- **`x cpu`**: hardware info + real-time load in one view, the most commonly used mode
- **`x cpu info`**: hardware info only — architecture, core counts, P/E cores, frequency and other static fields
- **`x cpu stat`**: real-time load only, down to per-core utilization
- **`x cpu endianness`**: detect byte order, handy for cross-compilation

## FAQ

### Q: stat shows an error or no data?

On macOS, `x cpu stat` requires python3 to call system APIs (`host_statistics64` for overall load, `host_processor_info` for per-core utilization). On Linux, it reads `/proc/stat` directly with no extra dependencies.

### Q: How do I use P-cores and E-cores in scripts?

P-cores are performance cores (high frequency, large cache), E-cores are efficiency cores (low power). For specific usage in scripts, see the "Compile tuning" section above. A few practical tips:

- **Compile tuning**: P-core count determines the optimal parallelism for `make -j`, typically set to P-cores + 1
- **Background task scheduling**: Limit low-priority tasks (like log rotation, backup sync) to within the E-core count to avoid competing for P-core resources
- **Performance monitoring**: In `x cpu stat`'s per-core utilization, the first N cores are typically P-cores — watch whether their loads are balanced

### Q: info shows too many fields — what should I focus on?

For a quick overview of CPU specs, `x cpu info --simple` is enough. The full output is useful for script integration or deep debugging, with fields like cache hierarchy (L1/L2/L3), flags, ARM feature flags, and other low-level details.
