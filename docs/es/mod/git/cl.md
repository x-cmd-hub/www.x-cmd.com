---
url: /es/mod/git/cl.md
---
# x git cl

Clonación ligera, omite los archivos grandes de LFS (GIT_LFS_SKIP_SMUDGE=1)


::: tip `cl` es una versión ligera de `clone` y establece GIT_LFS_SKIP_SMUDGE=1 para omitir los archivos LFS.
Adecuado para explorar rápidamente el código del repositorio sin archivos grandes.

Usa `clone` para una clonación completa (incluidos los archivos LFS).
:::


## Ejemplos

Ejemplo: clonación ligera de un repositorio de GitHub, omitir LFS

```sh
x git cl :gh/x-cmd/x-cmd
```

## Uso

```sh
x git cl <#1> <#2>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta o URL del repositorio (admite atajos :gh/:gt/:gl) |
| `#2` | directorio |
