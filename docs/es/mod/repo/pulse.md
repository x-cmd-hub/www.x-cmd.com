---
url: /es/mod/repo/pulse.md
---
# x repo pulse

Emite un TSV de instantánea de métricas de 9 columnas (date	release	mergedPR	openPR	closedIssue	openIssue	commit	pullRequest	issue) en 53 fechas de agrupación históricas (10 anuales + 12 mensuales + 31 diarias) en TTY y lo añade a ~/.x-repo/.stat/&lt;owner&gt;/&lt;repo&gt;/pulse.tsv


::: tip
Frente a `x repo card`: card produce deltas por ventana (p. ej. PRs añadidos en los últimos 30 días); pulse produce instantáneas puntuales en fechas históricas. card = delta, pulse = serie.
:::

::: tip
Funciona con cualquier repositorio (no hace falta ser el propietario). GraphQL se divide en 6 viajes de ida y vuelta (4 grupos de búsqueda + metadatos); una reconstrucción son unas 6 llamadas HTTP. El modo de adición solo emite la fila de hoy.
:::

::: tip
La columna `commit` es ahora mismo un marcador 0 (la obtención de /stats/commit_activity se pospuso en esta refactorización). Una historia aparte se encargará de conectarla.
:::

::: tip
Archivo ausente = modo de reconstrucción; archivo presente = modo de adición. Al volver a añadir la misma fecha se conserva la fila existente (sin duplicados).
:::


## Ejemplos

Primera ejecución: modo de reconstrucción, escribe 53 instantáneas de fechas de agrupación

```sh
x repo pulse x-bash/repo
```

Ejecuciones posteriores: modo de adición, añade una fila con la instantánea de hoy

```sh
x repo pulse x-bash/repo
```

También funciona en repositorios ajenos: las instantáneas se derivan de los deltas de la API de búsqueda

```sh
x repo pulse BurntSushi/ripgrep
```

## Uso

```sh
x repo pulse [FLAGS] [SUB_COMMAND]
```

## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `-h` | Mostrar la ayuda de pulse |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x repo pulse id](#x-repo-pulse-id) | Id del repositorio (p. ej. x-cmd/install); acepta owner/repo, gh/owner/repo, github.com/owner/repo; un @wtname final se elimina |


### x repo pulse id

Id del repositorio (p. ej. x-cmd/install); acepta owner/repo, gh/owner/repo, github.com/owner/repo; un @wtname final se elimina


- **Uso**:

```sh
x repo pulse id
```