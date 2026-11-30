---
url: /es/mod/epoch/store.md
---
# x epoch store

Operaciones de archivos epoch basadas en almacén (write, read, is, rm); admite anulaciones de ruta con --store/--fp


::: info
Resolución de ruta: --fp &lt;path&gt; lo anula todo; en caso contrario &lt;--store&gt;/&lt;key&gt; con --store=$___X_CMD_ROOT_DATA/epoch/store por defecto
:::

::: tip
¿Comprobación rápida de frescura de un archivo del almacén? Usa `x epoch store --le 5m <key>`; si se omite el subcomando, por defecto es is
:::

::: tip
¿Escribiste líneas de metadatos (p. ej. key=v version=2)? `read` solo toma la línea 1 (el epoch); usa `cat` / `tail -n +2` / `awk` para el resto
:::

::: tip
¿Necesitas precisión de milisegundos? Añade --real a write; el archivo queda 1710000000.123; is detecta el decimal y usa automáticamente precisión de milisegundos
:::


## Ejemplos

Ejemplo: marcar los artefactos de compilación con la época actual

```sh
x epoch store write build-artifacts
```

Ejemplo: los artefactos de compilación están frescos si se marcaron en la última hora

```sh
x epoch store is --le 1h build-artifacts
```

Ejemplo: leer la marca de tiempo de compilación (comparable en scripts)

```sh
x epoch store read build-artifacts
```

Ejemplo: limpiar la marca de compilación (sin error si falta)

```sh
x epoch store rm build-artifacts
```

Escenario: marcar metadatos del paquete + comprobación de TTL de 7 días (flujo completo)

```sh
x epoch store write pkg-meta && x epoch store is --le 7d pkg-meta
```

Escenario: inspeccionar el archivo completo (incluidas líneas de metadatos) tras escribir

```sh
x epoch store write pkg-meta && cat "$(x epoch store which pkg-meta)"
```

Escenario: marca de tiempo en la caché del usuario + comprobación de TTL de 1 día

```sh
x epoch store write --fp "$HOME/.local/cache/myapp.start.epoch" && x epoch store is --le 1d --fp "$HOME/.local/cache/myapp.start.epoch"
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x epoch store write](#x-epoch-store-write) | Escribir la época actual en &lt;store&gt;/&lt;key&gt; (línea 1 = epoch, líneas siguientes = metadatos) |
| [x epoch store read](#x-epoch-store-read) | Leer e imprimir &lt;store&gt;/&lt;key&gt; (solo la línea 1, el epoch) |
| [x epoch store is](#x-epoch-store-is) | Comprobar si &lt;store&gt;/&lt;key&gt; está dentro de una duración respecto a ahora (se requiere --le y/o --ge) |
| [x epoch store exist](#x-epoch-store-exist) | Comprobar si &lt;store&gt;/&lt;key&gt; existe (mediante resolución del almacén; salida 0/1, sin salida) |
| [x epoch store rm](#x-epoch-store-rm) | Eliminar &lt;store&gt;/&lt;key&gt; (sin error si el archivo falta) |
| [x epoch store which](#x-epoch-store-which) | Imprimir la ruta resuelta de &lt;store&gt;/&lt;key&gt; (sin E/S de archivos, solo resolución de ruta) |


### x epoch store write

Escribir la época actual en &lt;store&gt;/&lt;key&gt; (línea 1 = epoch, líneas siguientes = metadatos)


- **Ejemplos**:

Ejemplo: marcar los artefactos de compilación con la época actual

```sh
x epoch store write build-artifacts
```

Ejemplo: escribir en formato real (is detecta automáticamente la precisión de milisegundos)

```sh
x epoch store write --real build-artifacts
```

Ejemplo: escribe el epoch y luego añade líneas de metadatos; usa --fp para la caché del usuario

```sh
x epoch store write --fp "$HOME/.local/cache/myapp.start.epoch" k=v ver=2
```

- **Uso**:

```sh
x epoch store write [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--real` | Escribir segundos con decimales (p. ej. 1710000000.123); is usa automáticamente precisión de milisegundos |
| `--store` &lt;dir&gt; | Anular el directorio del almacén (por defecto $___X_CMD_ROOT_DATA/epoch/store) |
| `--fp` &lt;path&gt; | Usar una ruta de archivo completa explícita (anula --store + &lt;key&gt;) |


### x epoch store read

Leer e imprimir &lt;store&gt;/&lt;key&gt; (solo la línea 1, el epoch)


- **Ejemplos**:

Ejemplo: leer la marca de tiempo de los artefactos de compilación

```sh
x epoch store read build-artifacts
```

Ejemplo: usa --fp para una ruta explícita en la caché del usuario

```sh
x epoch store read --fp "$HOME/.local/cache/myapp.start.epoch"
```

- **Uso**:

```sh
x epoch store read [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--store` &lt;dir&gt; | Anular el directorio del almacén |
| `--fp` &lt;path&gt; | Usar una ruta de archivo completa explícita |


### x epoch store is

Comprobar si &lt;store&gt;/&lt;key&gt; está dentro de una duración respecto a ahora (se requiere --le y/o --ge)


- **Ejemplos**:

Ejemplo: los artefactos de compilación están frescos si se marcaron en la última hora

```sh
x epoch store is --le 1h build-artifacts
```

Ejemplo: los metadatos del paquete tienen entre 1 y 5 minutos

```sh
x epoch store is --le 5m --ge 1m pkg-meta
```

Ejemplo: usa --fp para comprobar el TTL de 1 día en la caché del usuario

```sh
x epoch store is --le 1d --fp "$HOME/.local/cache/myapp.start.epoch"
```

Ejemplo: la caché existe pero tiene más de 1 hora — necesita regenerarse

```sh
x epoch store is --ge 1h build-artifacts
```

- **Uso**:

```sh
x epoch store is [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--le`, `--in` &lt;duration&gt; | Límite superior: debe estar dentro de esta duración respecto a ahora (obligatorio salvo que se indique --ge); --in es un sinónimo |
| `--ge` &lt;duration&gt; | Límite inferior: debe tener al menos esta antigüedad (p. ej. 1h = al menos 1 hora) |
| `--store` &lt;dir&gt; | Anular el directorio del almacén |
| `--fp` &lt;path&gt; | Usar una ruta de archivo completa explícita (anula --store + &lt;key&gt;) |


### x epoch store exist

Comprobar si &lt;store&gt;/&lt;key&gt; existe (mediante resolución del almacén; salida 0/1, sin salida)


- **Ejemplos**:

Ejemplo: continuar solo si existe el archivo de caché

```sh
x epoch store exist build-artifacts
```

Ejemplo: la caché existe y tiene más de 1 hora — necesita regenerarse

```sh
x epoch store exist build-artifacts && x epoch store is --ge 1h build-artifacts
```

- **Uso**:

```sh
x epoch store exist [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--store` &lt;dir&gt; | Anular el directorio del almacén |
| `--fp` &lt;path&gt; | Usar una ruta de archivo completa explícita |


### x epoch store rm

Eliminar &lt;store&gt;/&lt;key&gt; (sin error si el archivo falta)


- **Ejemplos**:

Ejemplo: limpiar la marca de compilación (sin error si falta)

```sh
x epoch store rm build-artifacts
```

Ejemplo: usa --fp para eliminar una ruta explícita en la caché del usuario

```sh
x epoch store rm --fp "$HOME/.local/cache/myapp.start.epoch"
```

- **Uso**:

```sh
x epoch store rm [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--store` &lt;dir&gt; | Anular el directorio del almacén |
| `--fp` &lt;path&gt; | Usar una ruta de archivo completa explícita |


### x epoch store which

Imprimir la ruta resuelta de &lt;store&gt;/&lt;key&gt; (sin E/S de archivos, solo resolución de ruta)


- **Ejemplos**:

Ejemplo: imprimir la ruta completa de &lt;store&gt;/build-artifacts

```sh
x epoch store which build-artifacts
```

Ejemplo: usa --store para ver la ruta resuelta bajo un directorio personalizado

```sh
x epoch store which --store /tmp/alt build-artifacts
```

Ejemplo: --fp simplemente imprime la ruta explícita en la caché del usuario

```sh
x epoch store which --fp "$HOME/.local/cache/myapp.start.epoch"
```

- **Uso**:

```sh
x epoch store which [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--store` &lt;dir&gt; | Anular el directorio del almacén |
| `--fp` &lt;path&gt; | Usar una ruta de archivo completa explícita |
