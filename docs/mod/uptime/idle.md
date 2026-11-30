---
url: /mod/uptime/idle.md
---
# x uptime idle

Print cumulative idle seconds since boot (total across all cores)


::: tip
Linux reads /proc/uptime directly; macOS uses Python ctypes to call Mach API host_processor_info
:::


## Usage

```sh
x uptime idle
```