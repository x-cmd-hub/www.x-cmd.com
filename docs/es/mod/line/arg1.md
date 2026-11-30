---
url: /es/mod/line/arg1.md
---
# x line arg1

Pasa cada línea de la entrada estándar como $1 a una función de shell, una línea a la vez.

## Ejemplos

Añade el prefijo "item" a cada línea (genera "item 1", "item 2", etc.).

```sh
seq 5 | x line arg1 'echo item $1'
```

Procesa cada línea y muestra el valor de $1.

```sh
printf "%s\n" a b c | x line arg1 'echo got $1'
```

## Uso

```sh
x line arg1
```