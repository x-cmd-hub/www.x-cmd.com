---
url: /pt-br/mod/humantime/auto.md
---
# x humantime auto

Detectar automaticamente o tipo de entrada e converter (subcomando padrão)

## Exemplo

Exemplo: o inteiro é convertido automaticamente em 1h

```sh
x humantime 3600
```

Exemplo: a string é convertida automaticamente em 9000 segundos

```sh
x humantime 2h30m
```

## Uso

```sh
x humantime auto <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Valor de tempo (inteiro → legível, string → segundos) |
