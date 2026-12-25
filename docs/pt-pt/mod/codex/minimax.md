---
url: /pt-pt/mod/codex/minimax.md
---
# x codex minimax

Iniciar o codex e ligar ao modelo MiniMax.


::: tip
Por defeito, usa o módulo `x minimax` para configurar o modelo e a chave de API. Executa `x minimax init` para mudar de modelo ou reconfigurar a chave de API.
:::

::: tip
Liga-se através do endpoint Responses do MiniMax Token Plan. É necessária uma subscrição do MiniMax Token Plan e a respetiva chave de API.
:::


## Exemplos

A chave de API do MiniMax é configurada interativamente. Esta configuração é utilizada pelo módulo codex e também é aplicada a vários módulos de aplicações LLM, incluindo MiniMax e claude.

```sh
x minimax init
```

Com um único comando, a chave de API do MiniMax pode ser configurada diretamente. Essa configuração será depois usada pelo módulo codex e também alargada a outros módulos de aplicações LLM, como MiniMax e claude.

```sh
x minimax --cfg apikey="<your api key>"
```

Iniciar o codex e ligar ao modelo MiniMax.

```sh
x codex minimax
```

## Utilização

```sh
x codex minimax|mm
```