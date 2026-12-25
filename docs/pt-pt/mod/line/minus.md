---
url: /pt-pt/mod/line/minus.md
---
# x line minus

Filtra as linhas da entrada padrão removendo as que correspondem aos padrões especificados.

## Exemplos

Remove a linha que contém '2' da sequência de 1 a 5.

```sh
seq 5 | x line minus 2
```

Remove várias linhas (3, 5, 7) da sequência.

```sh
seq 10 | x line minus 3 5 7
```

## Utilização

```sh
x line minus
```