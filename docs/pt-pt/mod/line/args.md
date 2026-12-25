---
url: /pt-pt/mod/line/args.md
---
# x line args

Agrupa as linhas da entrada padrão em lotes de n linhas e processa cada lote com uma função de shell.

## Exemplos

Agrupa a cada 2 linhas e gera "group 1 2", "group 3 4", "group 5 6".

```sh
seq 6 | x line args -n 2 'echo group $1 $2'
```

Agrupa a cada 3 linhas e gera "batch 1 2 3", "batch 4 5 6", "batch 7 8 9".

```sh
seq 9 | x line args -n 3 'echo batch $1 $2 $3'
```

## Utilização

```sh
x line args
```