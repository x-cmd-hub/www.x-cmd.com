---
url: /es/mod/uptime.md
---
# x uptime

Comando `uptime` mejorado con salida YAML estructurada.

Muestra el tiempo de actividad del sistema, los usuarios conectados y las cargas medias (1/5/15 min).

Compatible con los backends nativos de uptime, busybox y cosmo (para Windows).



Las cargas medias indican cuán ocupado está el sistema: el número de procesos

que esperan la CPU o la E/S. Los tres valores muestran las tendencias a corto

plazo (1 min), medio plazo (5 min) y largo plazo (15 min).


::: tip Windows no tiene uptime nativo. x uptime usa automáticamente el binario cosmo.
Usa `x cosmo -h` para obtener más información sobre cosmo.
:::


## Ejemplos

Mostrar tiempo de actividad y carga en formato YAML (predeterminado)

```sh
x uptime
```

Mostrar la salida en bruto del comando uptime

```sh
x uptime --raw
```

Mostrar el tiempo de actividad en segundos

```sh
x uptime get
```

Mostrar los segundos de inactividad acumulados desde el arranque (suma de todos los núcleos)

```sh
x uptime idle
```

Mostrar tiempo de actividad, número de núcleos y porcentaje de inactividad

```sh
x uptime summary
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x uptime get](/es/mod/uptime/get.md) | Mostrar el tiempo de actividad del sistema en segundos |
| [x uptime get_](/es/mod/uptime/get_.md) | Interfaz interna, devuelve el tiempo de actividad en segundos mediante la variable x_ |
| [x uptime idle](/es/mod/uptime/idle.md) | Mostrar los segundos de inactividad acumulados desde el arranque (suma de todos los núcleos) |
| [x uptime idle_](/es/mod/uptime/idle_.md) | Interfaz interna, devuelve los segundos de inactividad mediante la variable x_ |
| [x uptime summary](/es/mod/uptime/summary.md) | Mostrar tiempo de actividad del sistema, número de núcleos de CPU y porcentaje de inactividad |
