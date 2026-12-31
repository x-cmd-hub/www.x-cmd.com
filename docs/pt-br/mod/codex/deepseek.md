---
url: /pt-br/mod/codex/deepseek.md
---
# x codex deepseek

Iniciar o codex e conectar ao modelo DeepSeek.


::: tip
Por padrão, usa o módulo `x deepseek` para configurar o modelo e a chave de API. Execute `x deepseek init` para trocar de modelo ou reconfigurar a chave de API.
:::

::: tip
O Codex tornará obsoleta a API chat/completions a partir da v0.80.0+, com suporte apenas para a API responses. Para continuar usando modelos que não suportam a API responses, execute `x env use codex=v0.80.0` para fazer downgrade.
:::


## Exemplo

A chave de API do deepseek é configurada interativamente. Esta configuração é utilizada pelo módulo codex e também é aplicada a vários módulos de aplicativos de LLM, incluindo deepseek e claude.

```sh
x deepseek init
```

Com um único comando, a chave de API do DeepSeek pode ser configurada diretamente. Essa configuração será então usada pelo módulo codex e também estendida a outros módulos de aplicativos de LLM, como DeepSeek e claude.

```sh
x deepseek --cfg apikey="<your api key>"
```

Iniciar o codex e conectar ao modelo DeepSeek.

```sh
x codex ds
```

## Uso

```sh
x codex deepseek|ds
```