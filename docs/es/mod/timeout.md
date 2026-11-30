---
url: /es/mod/timeout.md
---
# x timeout

Un envoltorio portable del comando `timeout` con recurrencia automática a busybox/cosmo.

Admite selección de señal, terminación forzada tras el tiempo de espera, modo verboso, primer plano y conservación del estado de salida.


::: tip
Para aplicar un tiempo límite a una función de shell en lugar de a un comando externo, usa el módulo `tmo`
:::

::: tip
Formato de duración: 1s, 1m, 1h, 1d (segundos, minutos, horas, días)
:::

::: tip
Si el comando termina antes del tiempo límite, sale con el estado propio del comando
:::


## Ejemplos

Ejemplo: Ejecutar comando con un tiempo límite de 10 segundos

```sh
x timeout 10s command arg1 arg2
```

Ejemplo: Ejecutar script con un tiempo límite de 30s, enviar la señal TERM

```sh
x timeout -s TERM 30s ./script.sh
```

Ejemplo: Ejecutar script con un tiempo límite de 30s, forzar la terminación tras 5s

```sh
x timeout -k 5s 30s ./script.sh
```

Ejemplo: Ejecutar comando con tiempo límite, mostrar la salida detallada

```sh
x timeout --verbose 10s ping example.com
```

Ejemplo: Ejecutar comando con tiempo límite, conservar el estado de salida

```sh
x timeout --preserve-status 60s some_command
```

## Uso

```sh
x timeout [OPTIONS] [FLAGS]
```

## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `-s`, `--signal` |  | Especificar la señal que se enviará al agotarse el tiempo |
| `-k`, `--kill-after` |  | Esperar un tiempo tras agotarse el tiempo antes de terminar el proceso a la fuerza |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--verbose`, `-v` | Mostrar salida detallada |
| `--preserve-status` | Conservar el estado de salida del comando incluso al agotarse el tiempo |
