---
url: /pt-br/mod/line/fromeq.md
---
# x line fromeq

Analisar uma string separada por sinais de igual e imprimir cada elemento em uma nova linha. Útil para analisar pares `key=value` como as variáveis de ambiente.


::: tip
Scripting: `fromeq_`
:::


## Exemplo

Analisar uma string separada por sinais de igual e imprimir cada elemento em uma nova linha.

```sh
x line fromeq "a=b=c"
```

Analisar uma variável de ambiente (ex. HOME=/home/user).

```sh
x line fromeq "$HOME"
```

## Uso

```sh
x line fromeq
```