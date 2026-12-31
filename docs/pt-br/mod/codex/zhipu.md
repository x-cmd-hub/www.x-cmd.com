---
url: /pt-br/mod/codex/zhipu.md
---
# x codex zhipu

Iniciar o codex e conectar ao modelo zhipu.


::: tip
Por padrão, usa o módulo `x zhipu` para configurar o modelo e a chave de API. Execute `x zhipu init` para trocar de modelo ou reconfigurar a chave de API.
:::

::: tip
O Codex tornará obsoleta a API chat/completions a partir da v0.80.0+, com suporte apenas para a API responses. Para continuar usando modelos que não suportam a API responses, execute `x env use codex=v0.80.0` para fazer downgrade.
:::


## Exemplo

A chave de API do zhipu é configurada interativamente. Esta configuração é utilizada pelo módulo codex e também é aplicada a vários módulos de aplicativos de LLM, incluindo zhipu e claude.

```sh
x zhipu --cfg
```

Com um único comando, a chave de API do zhipu pode ser configurada diretamente. Essa configuração será então usada pelo módulo codex e também estendida a outros módulos de aplicativos de LLM, como zhipu e claude.

```sh
x zhipu --cfg apikey="<your api key>"
```

Iniciar o codex e conectar ao modelo zhipu.

```sh
x codex zhipu
```

## Uso

```sh
x codex zhipu|glm
```