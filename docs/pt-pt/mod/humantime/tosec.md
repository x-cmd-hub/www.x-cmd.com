---
url: /pt-pt/mod/humantime/tosec.md
---
# x humantime tosec

Converter formato legível para segundos (inteiro por defeito, usa --decimal para decimal)


::: info
NÃO aceita `mo` (mês) nem `y` (ano) — para evitar ambiguidades e manter a análise inequívoca, `tosec_` trata apenas unidades de duração puras.
:::


## Exemplos

Exemplo: 2h30m para 9000 segundos (inteiro)

```sh
x humantime tosec 2h30m
```

Exemplo: saída decimal 9000.000

```sh
x humantime tosec --decimal 2h30m
```

Exemplo: 1 dia para 86400 segundos

```sh
x humantime tosec 1d
```

## Utilização

```sh
x humantime tosec <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | String de tempo (ex.: 1d, 2h30m, 90s) |
