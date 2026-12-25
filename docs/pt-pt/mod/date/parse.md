---
url: /pt-pt/mod/date/parse.md
---
# x date parse

Analisar uma string de tempo formatada num carimbo de tempo epoch (fmt predefinido '%Y-%m-%dT%H:%M:%S%z', usa o fuso do sistema quando não há deslocamento)

## Utilização

```sh
x date parse <#1> <#2>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | String de tempo (obrigatório) |
| `#2` | Formato fmt personalizado, opcional; aceita %Y %y %m %d %H %M %S %z %:z %% |
