---
url: /es/mod/epoch.md
---
# x epoch

Obtener, calcular y comprobar marcas de tiempo Unix epoch; admite segundos / milisegundos / diferencia / rango / almacén de archivos


::: tip
Cronometrar un script: `start=$(x epoch ms)` al principio, `x epoch minus "$start"` al final; añade -H para el formato 1h30m
:::

::: tip
¿El token o la caché está por caducar? `x epoch now --le 5m <ts>` para marcas de tiempo crudas; `x epoch store is --le 5m <key>` para archivos del almacén
:::

::: tip
¿Varios scripts comparten un archivo de caché/bloqueo? Usa el almacén: por defecto $___X_CMD_ROOT_DATA/epoch/store/&lt;key&gt;; usa --store para cambiar el directorio
:::

::: tip
Los subcomandos con sufijo `_` (get_/ms_/real_/real3_/now_/minus_/read_) son variantes silenciosas: asignan x_ en lugar de imprimir, para poder procesarlos en scripts
:::


## Ejemplos

Ejemplo: marca de tiempo actual en segundos

```sh
x epoch get
```

Ejemplo: marca de tiempo actual con decimales de milisegundos

```sh
x epoch real
```

Ejemplo: segundos desde esa marca de tiempo hasta ahora

```sh
x epoch minus 1710000000
```

Ejemplo: marcar los artefactos de compilación con la época actual

```sh
x epoch store write build-artifacts
```

Escenario: validar que el token tenga entre 10 min y 1 h (comprobación de caducidad inminente)

```sh
x epoch now --le 1h --ge 10m 1710000000
```

Escenario: comprobar que la marca de tiempo en la caché del usuario sea de los últimos 5 minutos

```sh
x epoch now --le 5m -f "$HOME/.local/cache/myapp.start.epoch"
```

Escenario: marcar metadatos del paquete + comprobación de TTL de 7 días (flujo completo)

```sh
x epoch store write pkg-meta && x epoch store is --le 7d pkg-meta
```

Escenario: marca de tiempo en la caché del usuario + comprobación de TTL de 1 día

```sh
x epoch store write --fp "$HOME/.local/cache/myapp.start.epoch" && x epoch store is --le 1d --fp "$HOME/.local/cache/myapp.start.epoch"
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x epoch get](/es/mod/epoch/get.md) | Obtener la marca de tiempo Unix actual (segundos enteros) |
| [x epoch ms](/es/mod/epoch/ms.md) | Obtener la marca de tiempo Unix actual (milisegundos enteros, p. ej. 1710000000123) |
| [x epoch real](/es/mod/epoch/real.md) | Obtener la marca de tiempo Unix actual (segundos con decimales de milisegundos, p. ej. 1710000000.123) |
| [x epoch day](/es/mod/epoch/day.md) | Número de día entero actual (epoch/86400, estable dentro del mismo día) |
| [x epoch river](/es/mod/epoch/river.md) | Algunas coordenadas en el río del tiempo |
| [x epoch minus](/es/mod/epoch/minus.md) | Calcular la diferencia entre marcas de tiempo, con salida opcional legible |
| [x epoch now](/es/mod/epoch/now.md) | Comprobar si una marca de tiempo está dentro de una duración respecto a ahora (se requiere --le y/o --ge) |
| [x epoch store](/es/mod/epoch/store.md) | Operaciones de archivos epoch basadas en almacén (write, read, is, rm); admite anulaciones de ruta con --store/--fp |
