---
url: /pt-pt/mod/epoch/river.md
---
# x epoch river

Algumas coordenadas no rio do tempo

## Exemplos

Exemplo: imprimir os anos de referência com os respetivos valores epoch (TSV ao usar pipe, alinhado automaticamente no tty)

```sh
x epoch river
```

Exemplo: enviar para column para obter uma tabela (--tsv = -s $'\t')

```sh
x epoch river | x column -t --tsv
```

## Utilização

```sh
x epoch river
```