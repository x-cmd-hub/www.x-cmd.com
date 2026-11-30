---
url: /de/mod/uptime/idle.md
---
# x uptime idle

Kumulative Leerlaufsekunden seit dem Boot ausgeben (Summe aller Kerne)


::: tip
Linux liest direkt /proc/uptime; macOS verwendet Python ctypes, um die Mach-API host_processor_info aufzurufen
:::


## Verwendung

```sh
x uptime idle
```