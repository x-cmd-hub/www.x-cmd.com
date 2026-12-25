---
url: /pt-pt/mod/line/fromeq.md
---
# x line fromeq

Analisar uma string separada por sinais de igual e imprimir cada elemento numa nova linha. Útil para analisar pares `key=value` como as variáveis de ambiente.


::: tip
Scripting: `fromeq_`
:::


## Exemplos

Analisar uma string separada por sinais de igual e imprimir cada elemento numa nova linha.

```sh
x line fromeq "a=b=c"
```

Analisar uma variável de ambiente (ex. HOME=/home/user).

```sh
x line fromeq "$HOME"
```

## Utilização

```sh
x line fromeq
```