---
url: /pt-pt/mod/humantime/auto.md
---
# x humantime auto

Detetar automaticamente o tipo de entrada e converter (subcomando predefinido)

## Exemplos

Exemplo: o inteiro é convertido automaticamente em 1h

```sh
x humantime 3600
```

Exemplo: a string é convertida automaticamente em 9000 segundos

```sh
x humantime 2h30m
```

## Utilização

```sh
x humantime auto <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Valor de tempo (inteiro → legível, string → segundos) |
