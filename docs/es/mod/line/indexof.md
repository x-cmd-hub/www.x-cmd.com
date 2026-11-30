---
url: /es/mod/line/indexof.md
---
# x line indexof

Encontrar el número de línea de la primera línea que contiene la cadena objetivo en un archivo o en la entrada estándar.


::: tip
Scripting: `indexof_` (admite el modo `--awk`/`--sh`)
:::


## Ejemplos

Encontrar el número de línea de "hello" en la entrada estándar.

```sh
x line indexof hello <<EOF hello world this is a test EOF
```

Encontrar el número de línea de "pattern" en el archivo.

```sh
x line indexof pattern /path/to/file
```

## Uso

```sh
x line indexof
```