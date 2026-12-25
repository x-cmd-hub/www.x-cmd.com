---
url: /pt-pt/mod/line/arg1.md
---
# x line arg1

Passa cada linha da entrada padrão como $1 para uma função de shell, uma linha de cada vez.

## Exemplos

Adiciona o prefixo "item" a cada linha (gera "item 1", "item 2", etc.).

```sh
seq 5 | x line arg1 'echo item $1'
```

Processa cada linha e mostra o valor de $1.

```sh
printf "%s\n" a b c | x line arg1 'echo got $1'
```

## Utilização

```sh
x line arg1
```