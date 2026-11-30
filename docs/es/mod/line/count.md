---
url: /es/mod/line/count.md
---
# x line count

Cuenta las líneas de la entrada estándar o de archivos, equivalente a `wc -l` pero solo devuelve el número.


::: tip
Scripting: `count_`
:::


## Ejemplos

Cuenta las líneas en varios archivos (imprime el total).

```sh
x line count LICENSE .gitignore
```

Cuenta las líneas de la entrada estándar.

```sh
x line count <LICENSE
```

## Uso

```sh
x line count
```