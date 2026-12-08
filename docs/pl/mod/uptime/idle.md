---
url: /pl/mod/uptime/idle.md
---
# x uptime idle

Wypisz skumulowane sekundy bezczynności od startu (suma wszystkich rdzeni)


::: tip
Linux czyta bezpośrednio /proc/uptime; macOS używa Python ctypes do wywołania API Mach host_processor_info
:::


## Użycie

```sh
x uptime idle
```