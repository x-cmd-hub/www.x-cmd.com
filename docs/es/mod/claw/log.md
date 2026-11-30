---
url: /es/mod/claw/log.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> log

Mostrar el registro del servicio de puerta de enlace (ordenado por cronología)


::: tip Los registros incluyen el procesamiento de mensajes y las marcas de latido de todas las plataformas IM.
De forma predeterminada se muestran las últimas 50 entradas de registro y luego se sigue la salida en vivo.

Se admiten entradas de varias líneas (p. ej., salida del Agente).

Los registros de depuración `D|claw:` están ocultos de forma predeterminada; usa --debug para mostrarlos.

Los registros de latido llevan el prefijo [HB] para facilitar su identificación.
:::


## Ejemplos

Escenario: Ver las últimas 50 entradas de registro en tiempo real para diagnosticar problemas recientes de procesamiento de mensajes o de latido

```sh
x claw log
```

Escenario: Ver los registros de los últimos 30 minutos

```sh
x claw log --since 30m
```

Escenario: Ver las últimas 100 entradas de registro

```sh
x claw log --last 100
```

Escenario: Ver el historial completo de registros

```sh
x claw log --all
```

Escenario: Ver los registros completos, incluida la información de depuración de claw

```sh
x claw log --debug
```

## Uso

```sh
x claw log [OPTIONS] [FLAGS]
```

## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--since` |  | Mostrar los registros desde el momento indicado |
| `--last` |  | Mostrar solo las últimas N entradas de registro de primer nivel |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--all` | Emitir el historial completo (de forma predeterminada se muestran las últimas 50 entradas) |
| `--debug` | Mostrar los registros de depuración del módulo claw (ocultos de forma predeterminada) |
