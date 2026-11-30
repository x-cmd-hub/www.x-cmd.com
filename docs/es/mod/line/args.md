---
url: /es/mod/line/args.md
---
# x line args

Agrupa las líneas de la entrada estándar en lotes de n líneas y procesa cada lote con una función de shell.

## Ejemplos

Agrupa cada 2 líneas y genera "group 1 2", "group 3 4", "group 5 6".

```sh
seq 6 | x line args -n 2 'echo group $1 $2'
```

Agrupa cada 3 líneas y genera "batch 1 2 3", "batch 4 5 6", "batch 7 8 9".

```sh
seq 9 | x line args -n 3 'echo batch $1 $2 $3'
```

## Uso

```sh
x line args
```