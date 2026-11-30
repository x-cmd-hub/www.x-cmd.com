---
url: /mod/ncdu.md
---
# x ncdu

ncdu (NCurses Disk Usage) is a disk usage analyzer with a text-mode user interface.

This module prioritizes the use of the local 'ncdu' command. If it's not present, the module will download 'ncdu' via 'pkg', run it directly without installation, and will not modify your environment or system dependencies.

## Examples

Use 'ncdu' to see the disk usage of the current directory.

```sh
x ncdu
```

Equivalent to the 'ncdu -h' command

```sh
x ncdu -- -h
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x ncdu --](/mod/ncdu/--.md) | Run the 'ncdu' command directly |
