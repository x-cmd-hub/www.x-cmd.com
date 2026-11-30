---
url: /mod/disk/cookbook-1.md
---

# APFS volumes confusing you? x disk groups by physical disk

The most annoying thing about `df` on macOS is how APFS containers split one disk into multiple volumes — df shows five or six mount points that add up to more than the actual disk capacity. Which disk is full? You can't even tell.

`x disk stat` groups by physical disk, auto-merging volumes from the same APFS container — no need to mentally calculate which volumes belong to the same disk. See the real usage per disk at a glance.

## Quick Start

```bash
x disk          # hardware info + usage table
```

![x disk](/image/mod/disk.1_1.webp)

Common subcommands:

- **`x disk`**: hardware info (model, SMART status, partition table) + usage table, the most comprehensive
- **`x disk stat`**: usage only, grouped by physical disk with APFS volumes auto-merged
- **`x disk ls`**: list all disks and partitions, clearly structured
- **`x disk mount`**: mount a device to a specified directory
- **`x disk umount`**: unmount a mounted filesystem
- **`x disk device`**: list or check available block devices


## FAQ

### Q: Why do df and x disk stat show different capacities?

Because of APFS containers. One physical disk gets split into Data, Home, VM, and other volumes by APFS. `df` shows each volume separately, which leads to double-counting. `x disk stat` groups by physical disk and auto-merges volumes from the same APFS container, showing the real usage per disk.

### Q: Should I use stat or ls?

- **`x disk stat`**: for usage — how full each disk is, how much is left, grouped by physical disk
- **`x disk ls`**: for structure — what partitions each disk has, equivalent to `diskutil list` on macOS or `lsblk` on Linux
- **`x disk`** (default): hardware info + usage in one view

### Q: How do I safely eject a USB drive?

`x disk eject` safely ejects removable media. Without arguments, it ejects all removable disks. You can also specify a device name (`/dev/disk3`) or mount path (`/Volumes/USB`). On macOS it uses `diskutil eject`, on Linux it prefers `udisksctl`.
