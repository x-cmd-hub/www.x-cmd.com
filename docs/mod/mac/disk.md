---
url: /mod/mac/disk.md
---
# x mac disk

Disk Management

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mac disk list](#x-mac-disk-list) | Show the list of disks |
| [x mac disk info](#x-mac-disk-info) | Check the disk information |
| [x mac disk eject](#x-mac-disk-eject) | Eject all the disks that can be ejected |
| [x mac disk fs](#x-mac-disk-fs) | List the types of file systems supported by the MacOS operating system |


### x mac disk list

Show the list of disks


- **Usage**:

```sh
x mac disk list|ls
```

### x mac disk info

Check the disk information


- **Usage**:

```sh
x mac disk info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Disk identifier, like /dev/disk0. |


### x mac disk eject

Eject all the disks that can be ejected


- **Usage**:

```sh
x mac disk eject
```

### x mac disk fs

List the types of file systems supported by the MacOS operating system


- **Usage**:

```sh
x mac disk fs
```