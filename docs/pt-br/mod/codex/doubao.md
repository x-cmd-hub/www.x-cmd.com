---
url: /pt-br/mod/codex/doubao.md
---
# x codex doubao

Iniciar o codex e conectar ao modelo doubao.


::: tip
Por padrão, usa o módulo `x doubao` para configurar o modelo e a chave de API do Coding Plan. Execute `x doubao init` para trocar de modelo ou reconfigurar a chave de API.
:::

::: tip
Como alternativa, use `export DOUBAO_API_KEY="<your api key>"` para configurar a chave de API do Doubao Coding Plan, permitindo que o codex acesse corretamente o modelo doubao.
:::


## Exemplo

A chave de API do Coding Plan do doubao é configurada interativamente. Esta configuração é utilizada pelo módulo codex e também é aplicada a vários módulos de aplicativos de LLM, incluindo doubao e claude.

```sh
x doubao init
```

Com um único comando, a chave de API do Coding Plan do doubao pode ser configurada diretamente. Essa configuração será então usada pelo módulo codex e também estendida a outros módulos de aplicativos de LLM, como doubao e claude.

```sh
x doubao --cfg codingapikey="<your api key>"
```

Iniciar o codex e conectar ao modelo doubao.

```sh
x codex doubao
```

## Uso

```sh
x codex doubao
```