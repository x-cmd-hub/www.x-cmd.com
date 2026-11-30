---
url: /mod/free/cookbook-3.md
---

# Linux Memory Model and x free Interpretation

## The Truth About Linux Memory Statistics

The Linux kernel adopts an **opportunistic caching** strategy: use free memory to cache file data whenever possible; release cache immediately when applications need memory.

`x free` reads `/proc/meminfo` to provide memory overview:

```
              total       used        free   shared  buff/cache   available
Mem:          31Gi        25Gi       2.1Gi    1.2Gi       4.2Gi        5.8Gi
Swap:         3.0Gi       2.5Gi      471Mi
```

## Field Meanings

| Field | Source | Description |
|-------|--------|-------------|
| **total** | MemTotal | Total physical memory |
| **used** | MemTotal - MemFree | Used memory (including cache) |
| **free** | MemFree | Completely free memory |
| **shared** | Shmem | Shared memory (tmpfs, etc.) |
| **buff/cache** | Buffers + Cached | File cache and buffers |
| **available** | MemAvailable | Kernel-estimated available memory |

**Key insight**: High `used` doesn't mean memory pressure, because `buff/cache` can be reclaimed anytime.

## Identities

```
total = used + free
used  = Applications + Kernel data + buff/cache
available ≈ free + reclaimable buff/cache
```

`available` is a kernel-estimated value, usually less than `free + buff/cache`, because some cache is active file pages that cannot be dropped immediately.

## Differences from macOS Version

The macOS version uses **Detail/vm_stat dual-layer view** to handle complex memory compression, while the Linux version maintains **single-layer standard format**:

- Linux has no memory compression mechanism (no compressed column)
- Linux `buff/cache` is equivalent to macOS `cache + purgeable`
- Linux uses standard `free` command format for easy user migration

## Color Coding

| Element | Color | Meaning |
|---------|-------|---------|
| **Mem:/Swap:** label | Cyan | Memory identifier |
| **used** | Changes by usage | >80% red, 50-80% yellow, <50% green |
| **free/available** | Changes by availability | Green for sufficient, red for tight |
| **buff/cache** | Green | Reclaimable cache |

Colors indicate memory pressure level, not absolute reclaimability.

## When to Worry

| Scenario | Criteria | Suggestion |
|----------|----------|------------|
| 🟢 **Healthy** | `available` > 20% total | No action needed |
| 🟡 **Attention** | `available` < 10% total | Watch trends |
| 🔴 **Danger** | `available` < 5% total | Close apps or add memory |

**Swap usage**: Light usage is normal, >80% indicates severe memory shortage.
