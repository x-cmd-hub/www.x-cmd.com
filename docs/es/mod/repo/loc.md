---
url: /es/mod/repo/loc.md
---
# x repo loc

Contar las líneas de código del clon local (tokei)


::: tip
Reparto con `x repo card`: card funciona solo por API y nunca toca el disco; loc es la única vía que clona o actualiza y lee un árbol de trabajo. Sus estadísticas de lenguaje también miden cosas distintas: el `language:` de card son **bytes** de GitHub linguist en la rama predeterminada, mientras que loc son **líneas físicas** del árbol local. linguist omite rutas vendorizadas o generadas que tokei sí cuenta, así que se espera que ambos discrepen.
:::

::: tip
`total.code` es el propio Total de tokei y **no** equivale a la suma de las filas por idioma: el código incrustado en otros archivos (bloques delimitados en Markdown, ...) cuenta para el Total pero no para su idioma anfitrión. El Total es la respuesta honesta a «cuántas líneas tiene este repositorio», así que se muestra tal cual en lugar de sustituirlo por una suma de aspecto más limpio.
:::

::: tip
Un árbol de trabajo con cambios sin commit hace que la actualización falle (el merge queda bloqueado). No es fatal: el árbol se cuenta tal como está en el disco, el YAML gana una línea `stale: true` y la cabecera de la tabla se anota con `(not refreshed)`. La forma `<id>@<wtname>` nunca provoca una actualización: cuenta ese worktree tal como está.
:::


## Ejemplos

Básico: el --auto predeterminado muestra una tabla coloreada en TTY y YAML en tubería/redirección

```sh
x repo loc jqlang/jq
```

Extrae el total: code / comments / blanks / files mediante yq

```sh
x repo loc --yml x-bash/repo | yq '.total'
```

Cuenta un worktree: @&lt;wtname&gt; apunta directamente a ese árbol y omite la actualización

```sh
x repo loc x-bash/repo@feat~auth
```

## Uso

```sh
x repo loc [FLAGS] [SUB_COMMAND]
```

## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--tty` | Forzar salida en tabla coloreada |
| `--yml` | Forzar salida YAML sin procesar |
| `--auto` | Seleccionar automáticamente el formato de salida (predeterminado; TTY -&gt; --tty, tubería/redirección -&gt; --yml) |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x repo loc id](#x-repo-loc-id) | Id del repositorio; se resuelve como cualquier otro subcomando de x repo: owner/repo, gh/owner/repo, una consulta difusa con / inicial o &lt;id&gt;@&lt;wtname&gt; para apuntar a un worktree |


### x repo loc id

Id del repositorio; se resuelve como cualquier otro subcomando de x repo: owner/repo, gh/owner/repo, una consulta difusa con / inicial o &lt;id&gt;@&lt;wtname&gt; para apuntar a un worktree


- **Uso**:

```sh
x repo loc id
```