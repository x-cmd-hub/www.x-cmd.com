---
url: /pt-pt/mod/codex/doubao.md
---
# x codex doubao

Iniciar o codex e ligar ao modelo doubao.


::: tip
Por defeito, usa o módulo `x doubao` para configurar o modelo e a chave de API do Coding Plan. Executa `x doubao init` para mudar de modelo ou reconfigurar a chave de API.
:::

::: tip
Em alternativa, usa `export DOUBAO_API_KEY="<your api key>"` para configurar a chave de API do Doubao Coding Plan, permitindo que o codex aceda corretamente ao modelo doubao.
:::


## Exemplos

A chave de API do Coding Plan do doubao é configurada interativamente. Esta configuração é utilizada pelo módulo codex e também é aplicada a vários módulos de aplicações LLM, incluindo doubao e claude.

```sh
x doubao init
```

Com um único comando, a chave de API do Coding Plan do doubao pode ser configurada diretamente. Essa configuração será depois usada pelo módulo codex e também alargada a outros módulos de aplicações LLM, como doubao e claude.

```sh
x doubao --cfg codingapikey="<your api key>"
```

Iniciar o codex e ligar ao modelo doubao.

```sh
x codex doubao
```

## Utilização

```sh
x codex doubao
```