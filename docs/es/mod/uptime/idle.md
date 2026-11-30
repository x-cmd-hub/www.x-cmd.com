---
url: /es/mod/uptime/idle.md
---
# x uptime idle

Mostrar los segundos de inactividad acumulados desde el arranque (suma de todos los núcleos)


::: tip
Linux lee /proc/uptime directamente; macOS usa Python ctypes para llamar a la API Mach host_processor_info
:::


## Uso

```sh
x uptime idle
```