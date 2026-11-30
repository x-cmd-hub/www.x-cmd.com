---
url: /mod/free/cookbook-1.md
---

# Mac Running Slow, Memory Full? The Hidden Truth About macOS Memory — x free Reveals All

Wondering if your Mac has enough memory? vm_stat is too raw, and Activity Monitor is too basic.

Try x free — x-cmd's free command designed specifically for macOS — and understand complex memory states at a glance.

## Quick Start

```bash
x free
```

![x free](/image/mod/free.1_1.webp)

x free splits memory info into three layers, each serving different needs:

- **Mem and Swap layer**: Check total memory and quickly judge if it's enough. If you don't want to deal with jargon, just focus on reusable.
- **Detail layer**: See where memory goes and understand memory usage by purpose. This is the key layer for memory analysis and performance optimization.
- **vm_stat layer**: View raw data from the system's low-level primitives. Unless you're an ops engineer or geek, you can ignore this in daily use.


## Design Philosophy

The core design goals of the `x free` module:

- **Provide usable abstractions for macOS users**: Reorganize raw `vm_stat` data into a logically clear Detail/vm_stat dual-layer view, making macOS's complex memory model understandable
- **Optimize display for Linux users**: Simplify traditional `free` command output, replacing the confusing `buff/cache` with the `reusable` concept for instant clarity

### Core Innovation: An Identity-Based Approximation Model

**This is not an official macOS model — it's an original memory comprehension framework from the x-cmd team.**

Facing macOS's complex memory statistics (dozens of counters like `wired`, `active`, `inactive`, `speculative`, `purgeable`), we derived a **simple identity**:

```
app + purgeable + cache ≈ active + inactive + spec
```

This equation is the core insight of `x free`:
- **Left side (Detail layer)**: Understand memory from the perspective of usage — applications, purgeable caches, file caches
- **Right side (vm_stat layer)**: Understand memory from the perspective of state — active, inactive, speculative

Through this identity, we **simplified macOS's complex memory statistics into 6 concepts** while **preserving key information**: which memory is user data (app), which is reclaimable (purgeable/cache), and which is system-reserved (wired).

**The value of this design**:
- 50% fewer fields than `vm_stat`, but retains 90% of the insight
- One more layer of abstraction than Activity Monitor, helping users understand "where did my memory go"
- Color and underline coding makes reclaimability visible at a glance

## Advanced Usage

### Real-Time Monitoring (Watch Memory Changes)

To observe memory usage trends, add the `-s` flag for continuous refresh:

```bash
x free -s 2   # Refresh every 2 seconds
```

Press `Ctrl + C` to stop monitoring.

### CSV Format (For Batch Processing)

If you need to import data into spreadsheets or scripts:

```bash
x free --csv   # Output in CSV format
```

## FAQ

### Q: How to quickly tell which type of program is eating memory?

Run x free and focus on the gap between used and app:
- If app is close to used, it's the program itself using memory (close it if needed)
- If app is much smaller than used, it's cache usage (usually normal)
- If wired stays high, the system kernel is using too much (consider restarting)

### Q: Is it normal if reusable is low but the computer isn't slow?

Yes. Low reusable doesn't mean immediate slowdown — it just means less "backup memory." macOS actively compresses memory (compressed), so even if reusable approaches 0, as long as compressed isn't continuously skyrocketing, the system runs fine. What you should really watch out for is reusable staying low AND compressed growing continuously.

### Q: Which view should I look at — Detail or vm_stat?

Check Detail (logical layer) for daily use — it directly tells you who's using memory and who's reclaimable. Check vm_stat (physical layer) for debugging — it matches Apple's official data and is good for troubleshooting anomalies.

This dual-layer design makes the complex macOS memory model clear and easy to understand.

### Q: How is this different from Task Manager?

`x free` displays more professional memory classification data:
- **wired**: Memory forcibly reserved by the system kernel, cannot be freed
- **active**: Memory actively used by programs
- **inactive**: Memory temporarily unused by programs (may be reclaimed at any time)
- **compressed**: Memory used after compression
- **cache**: File cache, can be freed at any time
