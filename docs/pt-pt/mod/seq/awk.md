---
url: /pt-pt/mod/seq/awk.md
---
# x seq awk

Use `x seq awk <range> '<awk-body>'` para executar um programa awk completo. A iteração é conduzida internamente pelo awk. O corpo do awk deve definir o corpo de uma função `iter(e)` (padrão: `{ print e; }`). Você também pode incluir blocos BEGIN/END para a preparação e o encerramento.

## Exemplos

Imprime 2, 4, 6, 8, 10 usando o modo awk completo.

```sh
x seq awk 1:5 '{ print e * 2; }'
```

Calcula a soma de 1..5 e imprime o resultado.

```sh
x seq awk 1:5 '{ sum += e } END { print "sum =", sum }'
```

## Utilização

```sh
x seq awk
```