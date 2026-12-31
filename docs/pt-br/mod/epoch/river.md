---
url: /pt-br/mod/epoch/river.md
---
# x epoch river

Algumas coordenadas no rio do tempo

## Exemplo

Exemplo: imprimir os anos de referência com seus valores epoch (TSV ao usar pipe, alinhado automaticamente no tty)

```sh
x epoch river
```

Exemplo: enviar para column para obter uma tabela (--tsv = -s $'\t')

```sh
x epoch river | x column -t --tsv
```

## Uso

```sh
x epoch river
```