---
url: /pt-pt/mod/codex/kimi.md
---
# x codex kimi

Iniciar o codex e ligar ao modelo kimi k2.


::: tip
Por defeito, usa o módulo `x moonshot` para configurar o modelo e a chave de API. Executa `x moonshot init` para mudar de modelo ou reconfigurar a chave de API.
:::

::: tip
O Codex vai descontinuar a API chat/completions a partir da v0.80.0+, passando a ter suporte apenas à API responses. Para continuar a usar modelos que não têm suporte à API responses, executa `x env use codex=v0.80.0` para fazer downgrade.
:::


## Exemplos

A chave de API do kimi é configurada interativamente. Esta configuração é utilizada pelo módulo codex e também é aplicada a vários módulos de aplicações LLM, incluindo moonshot e claude.

```sh
x moonshot --cfg
```

Com um único comando, a chave de API do Kimi pode ser configurada diretamente. Essa configuração será depois usada pelo módulo codex e também alargada a outros módulos de aplicações LLM, como moonshot e claude.

```sh
x moonshot --cfg apikey="<your api key>"
```

Iniciar o codex e ligar ao modelo kimi k2.

```sh
x codex kimi
```

## Utilização

```sh
x codex kimi
```