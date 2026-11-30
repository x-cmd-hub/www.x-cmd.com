---
url: /mod/host.md
---
# x host

Manage local hostname to IP address mappings via /etc/hosts file.

Provides safe editing with automatic backup and sudo privilege handling.


::: tip Use 'x host' or 'x host app' for interactive display with pagination
Use 'x host cat' for full output in pipe scripts

Editing requires sudo privileges for /etc/hosts
:::


## Examples

Example: Display hosts with TTY-aware pagination

```sh
x host
```

Example: View all hostname mappings (pipe-friendly)

```sh
x host cat
```

Example: Get IP address for localhost

```sh
x host get localhost
```

Example: Add local dev domain mapping

```sh
x host ed myapp.local=192.168.1.100
```

Example: Remove hostname mapping

```sh
x host ed -myapp.local
```

Example: Interactive fuzzy finder for hosts

```sh
x host fz
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x host cat](/mod/host/cat.md) | Display the hosts file content |
| [x host get](/mod/host/get.md) | Get IP address for a hostname |
| [x host ed](/mod/host/ed.md) | Edit hosts file entries |
| [x host fz](/mod/host/fz.md) | Interactive fuzzy finder for hosts |
| [x host app](/mod/host/app.md) | Display hosts with TTY-aware pagination |
