---
url: /pt-pt/mod/uptime/idle.md
---
# x uptime idle

Apresentar os segundos de inatividade acumulados desde o arranque (todos os núcleos)


::: tip
O Linux lê /proc/uptime diretamente; o macOS usa Python ctypes para chamar a API Mach host_processor_info
:::


## Utilização

```sh
x uptime idle
```