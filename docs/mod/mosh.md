---
url: /mod/mosh.md
---
# x mosh

Mosh (https://mosh.org/) is an interactive SSH alternative that supports roaming, intermittent connections, intelligent local echo and line editing.

This module prioritizes using the local mosh command. If it's not available, it will download and run via pixi, requiring no installation and impacting neither your environment nor system dependencies (Windows is not yet supported).

For more information about pixi, please visit https://prefix.dev/ or run `pixi --help`.

## Examples

Connect to a remote server

```sh
x mosh root@192.168.1.134
```

Select Mosh UDP 80 port

```sh
x mosh -p 80 root@192.168.1.134
```

Connect to a remote server using 2222 port

```sh
x mosh --ssh="ssh -p 2222" root@192.168.1.134
```

Equivalent to the 'mosh -h' command

```sh
x mosh -- -h
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mosh --](/mod/mosh/--.md) | Run the 'mosh' command directly |
