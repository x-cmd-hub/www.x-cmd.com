---
url: /pt-br/mod/date/parse.md
---
# x date parse

Analisar uma string de tempo formatada em um carimbo de tempo epoch (fmt padrão '%Y-%m-%dT%H:%M:%S%z', usa o fuso do sistema quando não há deslocamento)

## Uso

```sh
x date parse <#1> <#2>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | String de tempo (obrigatório) |
| `#2` | Formato fmt personalizado, opcional; aceita %Y %y %m %d %H %M %S %z %:z %% |
