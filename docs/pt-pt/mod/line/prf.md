---
url: /pt-pt/mod/line/prf.md
---
# x line prf

Formata e imprime cada linha da entrada padrão usando uma string de formato no estilo printf.

## Exemplos

Adiciona o prefixo "item_" a cada linha.

```sh
seq 3 | x line prf "item_%s\n"
```

Formata cada linha com um padrão personalizado.

```sh
seq 10 10 30 | x line prf "%d -> %d\n"
```

## Utilização

```sh
x line prf
```