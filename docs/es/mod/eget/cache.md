---
url: /es/mod/eget/cache.md
---
# x eget cache

Gestión unificada de las cachés de eget (archivos raw + binarios snap extraídos)


::: tip eget mantiene dos cachés:
- `cache/<owner>--<repo>/<version>/<asset>` — archivo descargado en bruto, verificado con SHA-256.
  - `snap/<owner>--<repo>/<version>/bin/<binary>` — binario extraído y listo para ejecutar.

`snap` / `use` / `upgrade` comparten la caché snap; `download` usa por defecto la caché de archivos.
:::

::: tip `clear` aplica políticas distintas: el archivo conserva N versiones por repositorio (5 por defecto); snap conserva solo `.default-version` (el binario activo).
La versión predeterminada de snap está protegida frente a `clear`: para eliminarla, usa `rm <owner/repo>` o `purge`.
:::


## Ejemplos

Listar todas las entradas de la caché (columnas KIND / REPO / VERSION / BYTES)

```sh
x eget cache ls
```

Mostrar la ruta y el tamaño de las tres cachés (archive / snap / use list)

```sh
x eget cache info
```

Vaciar: archive conserva 5 versiones por repositorio; snap conserva solo .default-version

```sh
x eget cache clear 5
```

Eliminar la caché de archivo + snap de un repositorio

```sh
x eget cache rm jqlang/jq
```

Eliminar por URL (equivalente a owner/repo)

```sh
x eget cache rm https://github.com/jqlang/jq
```

Purgar todo (irreversible)

```sh
x eget cache purge
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x eget cache ls](#x-eget-cache-ls) | Listar las entradas de las cachés archive + snap (TSV: KIND / REPO / VERSION / BYTES / PATH) |
| [x eget cache info](#x-eget-cache-info) | Mostrar la ruta y el tamaño de las tres cachés |
| [x eget cache clear](#x-eget-cache-clear) | Recortar las versiones antiguas (archive conserva N por repositorio, 5 por defecto; snap conserva .default-version) |
| [x eget cache purge](#x-eget-cache-purge) | Borrar ambas cachés (irreversible) |
| [x eget cache rm](#x-eget-cache-rm) | Eliminar un único repositorio de ambas cachés |


### x eget cache ls

Listar las entradas de las cachés archive + snap (TSV: KIND / REPO / VERSION / BYTES / PATH)


- **Ejemplos**:

Listar todas las entradas de la caché

```sh
x eget cache ls
```

Mostrar las primeras entradas

```sh
x eget cache ls | head
```

- **Uso**:

```sh
x eget cache ls
```

### x eget cache info

Mostrar la ruta y el tamaño de las tres cachés


- **Ejemplos**:

Mostrar la ruta y el tamaño de archive / snap / use list

```sh
x eget cache info
```

- **Uso**:

```sh
x eget cache info
```

### x eget cache clear

Recortar las versiones antiguas (archive conserva N por repositorio, 5 por defecto; snap conserva .default-version)


- **Ejemplos**:

Vaciar: archive conserva 5 versiones por repositorio; snap conserva solo .default-version

```sh
x eget cache clear 5
```

Eliminar todos los archivos, snap conserva solo .default-version

```sh
x eget cache clear 0
```

- **Uso**:

```sh
x eget cache clear
```

### x eget cache purge

Borrar ambas cachés (irreversible)


- **Ejemplos**:

Purgar todo (irreversible; el siguiente use/snap vuelve a descargar)

```sh
x eget cache purge
```

- **Uso**:

```sh
x eget cache purge
```

### x eget cache rm

Eliminar un único repositorio de ambas cachés


- **Ejemplos**:

Eliminar por owner/repo

```sh
x eget cache rm jqlang/jq
```

Eliminar por URL (equivalente a owner/repo)

```sh
x eget cache rm https://github.com/jqlang/jq
```

- **Uso**:

```sh
x eget cache rm
```