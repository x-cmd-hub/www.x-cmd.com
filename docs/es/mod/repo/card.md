---
url: /es/mod/repo/card.md
---
# x repo card

Emitir una tarjeta de puntuación del repositorio: 1 GraphQL (con 24 recuentos de búsqueda aliaseados y totales históricos) + 1 REST /stats/commit_activity, --auto por defecto (tabla en TTY / YAML en tubería), solo API, no toca el clon local


::: tip
`--verbose` delega en `x repo loc`: en TTY añade la misma tabla tras la tarjeta y en YAML añade `loc:` / `locTotal:` / `locPath:` (renombrados para que no choquen con el `total:` de la propia tarjeta). Sin la opción, card sigue siendo solo API y nunca toca el disco.
:::

::: tip
Sin dependencia de un clon local: head / lastCommit y el recuento de commits provienen todos de la API de GitHub, de modo que la tarjeta funciona en repositorios aún no clonados: no hace falta ejecutar antes `x repo <id>`.
:::

::: tip
La salida por tubería o redirección es YAML sin procesar; YAML 1.2 es un superconjunto de JSON para estos campos escalares, así que la extracción posterior con `yq` funciona: p. ej. `x repo card x-cmd/install | yq '.popularity'`.
:::

::: tip
Secciones YAML: `about:` (descripción / licencia / página de inicio / head / última versión / momento de recolección), `timeline:` (creación / último commit / fecha del último lanzamiento), `popularity:` (star / watcher / fork / release / contributor / pullRequest / issue), `language:` + `totalLine` (bytes de linguist), `recent:` (recuentos de release / PR fusionados / PR abiertos / issues cerrados / issues abiertos / commits en las ventanas de 30d / 60d / 90d / 180d / 360d / 720d), `total:` (las mismas seis métricas en toda la historia del repositorio).
:::

::: tip
**Cómo leer las métricas por ventana**: `mergedPR` / `openPR` / `closedIssue` / `openIssue` filtran todas por **momento de creación** (`created:>since`), mientras que abierto / fusionado / cerrado es el estado **en el momento de la consulta**, no una instantánea al final de la ventana. Así, `last180d openPR: 47` significa «47 de los PR abiertos en los últimos 180 días siguen abiertos ahora», no «había 47 PR abiertos hace 180 días». Consecuencias: `openPR` / `openIssue` miden la cola pendiente, no el flujo — crecen de forma monótona con la longitud de la ventana y convergen al total actual de elementos abiertos (la fila `total:`); y `mergedPR + openPR + cerrados sin fusionar = PR creados en esa ventana`, siendo las tres mutuamente excluyentes pero no exhaustivas entre sí.
:::

::: tip
**Autenticación de GitHub**: card necesita un token para ser fiable (el GraphQL anónimo está limitado a 60 peticiones/hora). Orden de resolución del token: `gh auth token`, luego `$GH_TOKEN`, luego `$GITHUB_TOKEN`.
:::


## Ejemplos

Básico: el --auto predeterminado muestra una tabla coloreada en TTY y YAML en tubería/redirección (6 ventanas fijas más una fila de total)

```sh
x repo card jqlang/jq
```

Con recuento de líneas: añade el resultado de x repo loc (la única vía que toca el disco)

```sh
x repo card --verbose jqlang/jq
```

Extrae la sección popularity mediante yq

```sh
x repo card x-cmd/install | yq '.popularity'
```

Guardar como YAML: --yml fija la salida sin procesar y redirige a un archivo para herramientas posteriores

```sh
x repo card --yml x-cmd/install > card.yml
```

## Uso

```sh
x repo card [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--days` |  | Añadir una ventana de estadísticas de N días (90 por defecto; las ventanas 30/60/180/360/720 están siempre presentes y un valor duplicado se colapsa) |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--tty` | Forzar salida en tabla coloreada |
| `--yml` | Forzar salida YAML sin procesar |
| `--auto` | Seleccionar automáticamente el formato de salida (predeterminado; TTY -&gt; --tty, tubería/redirección -&gt; --yml) |
| `--verbose`, `-v` | Añade el recuento de líneas de x repo loc (clona o actualiza el repositorio: la única vía de card que toca el disco) |
| `-h` | Mostrar la ayuda de card |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x repo card id](#x-repo-card-id) | Id del repositorio (p. ej. x-cmd/install); acepta owner/repo, gh/owner/repo, github.com/owner/repo; un @wtname final se elimina |


### x repo card id

Id del repositorio (p. ej. x-cmd/install); acepta owner/repo, gh/owner/repo, github.com/owner/repo; un @wtname final se elimina


- **Uso**:

```sh
x repo card id
```