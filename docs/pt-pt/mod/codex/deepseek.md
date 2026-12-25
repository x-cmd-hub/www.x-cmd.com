---
url: /pt-pt/mod/codex/deepseek.md
---
# x codex deepseek

Iniciar o codex e ligar ao modelo DeepSeek.


::: tip
Por defeito, usa o módulo `x deepseek` para configurar o modelo e a chave de API. Executa `x deepseek init` para mudar de modelo ou reconfigurar a chave de API.
:::

::: tip
O Codex vai descontinuar a API chat/completions a partir da v0.80.0+, passando a ter suporte apenas à API responses. Para continuar a usar modelos que não têm suporte à API responses, executa `x env use codex=v0.80.0` para fazer downgrade.
:::


## Exemplos

A chave de API do deepseek é configurada interativamente. Esta configuração é utilizada pelo módulo codex e também é aplicada a vários módulos de aplicações LLM, incluindo deepseek e claude.

```sh
x deepseek init
```

Com um único comando, a chave de API do DeepSeek pode ser configurada diretamente. Essa configuração será depois usada pelo módulo codex e também alargada a outros módulos de aplicações LLM, como DeepSeek e claude.

```sh
x deepseek --cfg apikey="<your api key>"
```

Iniciar o codex e ligar ao modelo DeepSeek.

```sh
x codex ds
```

## Utilização

```sh
x codex deepseek|ds
```