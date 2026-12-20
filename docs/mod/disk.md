---
url: /mod/disk.md
---
# x disk

Disk tool: device management and mount/unmount, cross-platform unified output, TTY colors and --tsv machine-readable output


::: tip Disk tool with device management and mount/unmount operations
Cross-platform with TTY color support and --tsv output for stat.
:::


## Examples

Example: Display full disk overview (info + stat table)

```sh
x disk
```

Example: Show disk hardware info only

```sh
x disk info
```

Example: Show basic disk info

```sh
x disk info --simple
```

Example: Force cache refresh, re-fetch disk info

```sh
x disk info --fresh
```

Example: Show filesystem usage table

```sh
x disk stat
```

Example: TSV output (scripting friendly)

```sh
x disk stat --tsv
```

Example: List disks and partitions

```sh
x disk ls
```

Example: Eject all removable disks

```sh
x disk eject
```

Example: Eject a specific disk device

```sh
x disk eject /dev/disk3
```

Example: Mount device to mount point

```sh
x disk mount /dev/sdb1 /mnt/usb
```

Example: Mount device with options

```sh
x disk mount /dev/sdb1 /mnt/usb --options rw,noatime
```

Example: Unmount a mounted filesystem

```sh
x disk umount /mnt/usb
```

Example: Lazy unmount (even if busy)

```sh
x disk umount --lazy /mnt/usb
```

Example: Remount as read-only

```sh
x disk remount /mnt/usb ro
```

Example: Remount as read-write

```sh
x disk remount /mnt/usb rw
```

Example: List all available devices and mount status

```sh
x disk device ls
```

Example: Show detailed device info

```sh
x disk device info /dev/sdb
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x disk sum](/mod/disk/sum.md) | Shows physical disk hardware info, then a filesystem usage table(same as running bare "x disk") |
| [x disk info](/mod/disk/info.md) | Show static disk/volume hardware information only — no usage stats. |
| [x disk stat](/mod/disk/stat.md) | Show filesystem usage in compact table format, grouped by physical disk. |
| [x disk ls](/mod/disk/ls.md) | Show compact tabular listing of disks and partitions. |
| [x disk eject](/mod/disk/eject.md) | Eject removable media (USB drives, optical discs, etc.). |
| [x disk mount](/mod/disk/mount.md) | Mount a device to a mount point directory. |
| [x disk umount](/mod/disk/umount.md) | Unmount a mounted filesystem. |
| [x disk remount](/mod/disk/remount.md) | Remount a filesystem with different options. |
| [x disk device](/mod/disk/device.md) | List or inspect available block devices. |
