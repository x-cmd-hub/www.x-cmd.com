---
url: /pt-br/mod/uptime/idle.md
---
# x uptime idle

Exibir os segundos de inatividade acumulados desde a inicialização (todos os núcleos)


::: tip
O Linux lê /proc/uptime diretamente; o macOS usa Python ctypes para chamar a API Mach host_processor_info
:::


## Uso

```sh
x uptime idle
```