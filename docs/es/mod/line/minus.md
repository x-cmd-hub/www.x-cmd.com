---
url: /es/mod/line/minus.md
---
# x line minus

Filtra las líneas de la entrada estándar eliminando las que coinciden con los patrones indicados.

## Ejemplos

Elimina la línea que contiene '2' de la secuencia 1 a 5.

```sh
seq 5 | x line minus 2
```

Elimina varias líneas (3, 5, 7) de la secuencia.

```sh
seq 10 | x line minus 3 5 7
```

## Uso

```sh
x line minus
```