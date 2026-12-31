---
url: /pt-br/mod/codex/minimax.md
---
# x codex minimax

Iniciar o codex e conectar ao modelo MiniMax.


::: tip
Por padrão, usa o módulo `x minimax` para configurar o modelo e a chave de API. Execute `x minimax init` para trocar de modelo ou reconfigurar a chave de API.
:::

::: tip
Conecta-se pelo endpoint Responses do MiniMax Token Plan. É necessária uma assinatura do MiniMax Token Plan e sua chave de API.
:::


## Exemplo

A chave de API do MiniMax é configurada interativamente. Esta configuração é utilizada pelo módulo codex e também é aplicada a vários módulos de aplicativos de LLM, incluindo MiniMax e claude.

```sh
x minimax init
```

Com um único comando, a chave de API do MiniMax pode ser configurada diretamente. Essa configuração será então usada pelo módulo codex e também estendida a outros módulos de aplicativos de LLM, como MiniMax e claude.

```sh
x minimax --cfg apikey="<your api key>"
```

Iniciar o codex e conectar ao modelo MiniMax.

```sh
x codex minimax
```

## Uso

```sh
x codex minimax|mm
```