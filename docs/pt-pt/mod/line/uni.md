---
url: /pt-pt/mod/line/uni.md
---
# x line uni

Remover as linhas duplicadas da entrada padrão e imprimir apenas a primeira ocorrência. Usa um conjunto para pesquisa em O(1), mais rápido do que `sort | uniq`.

## Exemplos

Remover duplicados de duas listas de números (1, 2, 3 e 3, 2, 1) e imprimir a sequência única 1, 2, 3.

```sh
{ seq 1 3; seq 3 1; } | x line uni
```

Mostrar todos os comandos em /bin e /usr/bin, sendo cada comando listado apenas uma vez.

```sh
{ ls /bin /usr/bin; } | x line uni
```

## Utilização

```sh
x line uni
```