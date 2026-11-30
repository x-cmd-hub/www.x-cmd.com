---
url: /es/mod/epoch/now.md
---
# x epoch now

Comprobar si una marca de tiempo está dentro de una duración respecto a ahora (se requiere --le y/o --ge)


::: tip
¿El cron se ejecuta demasiado a menudo? En tu script, `x epoch now --le 1m $(cat ts.txt)` sale con 1 si no está dentro del último minuto
:::

::: tip
El epoch entero usa precisión de segundos; el epoch fraccionario (p. ej. 1710000000.123) usa precisión de milisegundos automáticamente, is también lo detecta
:::


## Ejemplos

Ejemplo: comprobar si la marca de tiempo está dentro de los últimos 5 minutos (comprobación típica de caducidad de token)

```sh
x epoch now --le 5m 1710000000
```

Ejemplo: comprobar si la marca de tiempo tiene entre 10 minutos y 1 hora

```sh
x epoch now --le 1h --ge 10m 1710000000
```

Ejemplo: comprobar el TTL de 30 días en la marca de tiempo de la caché del usuario

```sh
x epoch now --le 30d -f "$HOME/.local/cache/myapp.start.epoch"
```

## Uso

```sh
x epoch now
```