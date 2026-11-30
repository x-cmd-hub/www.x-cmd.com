---
url: /mod/bwh/iso.md
---
# x bwh iso

Manage ISO images for your VPS.

## Examples

View installed image information and provide installed image information.

```sh
x bwh iso
```

View currently installed image information

```sh
x bwh iso current
```

Set the ISO image to boot from to ubuntu-20.04-x86_64

```sh
x bwh iso mount ubuntu-20.04-x86_64
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x bwh iso current](#x-bwh-iso-current) | View current mirror information |
| [x bwh iso ls](#x-bwh-iso-ls) | View the array of available OS |
| [x bwh iso unmount](#x-bwh-iso-unmount) | Removes ISO image and configures VM to boot from primary storage. |
| [x bwh iso mount](#x-bwh-iso-mount) | Sets ISO image to boot from. |


### x bwh iso current

View current mirror information


- **Usage**:

```sh
x bwh iso current
```

### x bwh iso ls

View the array of available OS


- **Usage**:

```sh
x bwh iso ls
```

### x bwh iso unmount

Removes ISO image and configures VM to boot from primary storage.


- **Usage**:

```sh
x bwh iso unmount
```

### x bwh iso mount

Sets ISO image to boot from.


- **Usage**:

```sh
x bwh iso mount
```