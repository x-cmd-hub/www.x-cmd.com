---
url: /pt-pt/mod/codex/zhipu.md
---
# x codex zhipu

Iniciar o codex e ligar ao modelo zhipu.


::: tip
Por defeito, usa o módulo `x zhipu` para configurar o modelo e a chave de API. Executa `x zhipu init` para mudar de modelo ou reconfigurar a chave de API.
:::

::: tip
O Codex vai descontinuar a API chat/completions a partir da v0.80.0+, passando a ter suporte apenas à API responses. Para continuar a usar modelos que não têm suporte à API responses, executa `x env use codex=v0.80.0` para fazer downgrade.
:::


## Exemplos

A chave de API do zhipu é configurada interativamente. Esta configuração é utilizada pelo módulo codex e também é aplicada a vários módulos de aplicações LLM, incluindo zhipu e claude.

```sh
x zhipu --cfg
```

Com um único comando, a chave de API do zhipu pode ser configurada diretamente. Essa configuração será depois usada pelo módulo codex e também alargada a outros módulos de aplicações LLM, como zhipu e claude.

```sh
x zhipu --cfg apikey="<your api key>"
```

Iniciar o codex e ligar ao modelo zhipu.

```sh
x codex zhipu
```

## Utilização

```sh
x codex zhipu|glm
```