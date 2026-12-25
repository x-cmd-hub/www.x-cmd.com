---
url: /pt-pt/mod/eget/detect-scoring2.md
---
# x eget detect-scoring2

Executar BISCORING (pontuação bidirecional entre plataformas) — conta apenas assets projetados para a plataforma de destino e rejeita fallbacks com conflito rígido


::: tip Mesma forma que `detect-test`, mas usa BISCORING: cada asset é pontuado contra todas as 6 plataformas; um candidato da plataforma de destino só conta se a sua pontuação nessa plataforma for igual ao seu máximo multiplataforma (o asset foi PROJETADO para essa plataforma).
Nos casos em que o upstream não lançou um binário (por exemplo, h5i em darwin/amd64), a pontuação de plataforma única revela um fallback com conflito rígido e pontuação 5; scoring2 falha corretamente, expondo a lacuna do upstream.

O algoritmo predefinido de `x eget download` / `resolve` continua a ser scoring; define `___X_CMD_EGET_DETECT_MODE=scoring2` para mudar.
:::


## Exemplos

Ver o resultado do BISCORING para h5i (deve falhar no Mac Intel)

```sh
x eget detect-scoring2 h5i-dev/h5i
```

BISCORING em darwin/arm64 (deve escolher aarch64-apple-darwin)

```sh
x eget detect-scoring2 -s darwin/arm64 h5i-dev/h5i
```

## Utilização

```sh
x eget detect-scoring2 [OPTIONS]
```

## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `-s`, `--system` |  | Plataforma de destino (predefinição: o sistema atual) |
| `-t`, `--tag` |  | Especificar a tag de versão da release |
