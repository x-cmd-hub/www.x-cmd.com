---
url: /pt-br/mod/line/uni.md
---
# x line uni

Deduplicar as linhas da entrada padrão e imprimir apenas a primeira ocorrência. Usa um conjunto para busca em O(1), mais rápido que `sort | uniq`.

## Exemplo

Deduplicar duas listas de números (1, 2, 3 e 3, 2, 1) e imprimir a sequência única 1, 2, 3.

```sh
{ seq 1 3; seq 3 1; } | x line uni
```

Mostrar todos os comandos em /bin e /usr/bin, cada comando listado apenas uma vez.

```sh
{ ls /bin /usr/bin; } | x line uni
```

## Uso

```sh
x line uni
```