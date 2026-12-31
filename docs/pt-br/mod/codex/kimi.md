---
url: /pt-br/mod/codex/kimi.md
---
# x codex kimi

Iniciar o codex e conectar ao modelo kimi k2.


::: tip
Por padrão, usa o módulo `x moonshot` para configurar o modelo e a chave de API. Execute `x moonshot init` para trocar de modelo ou reconfigurar a chave de API.
:::

::: tip
O Codex tornará obsoleta a API chat/completions a partir da v0.80.0+, com suporte apenas para a API responses. Para continuar usando modelos que não suportam a API responses, execute `x env use codex=v0.80.0` para fazer downgrade.
:::


## Exemplo

A chave de API do kimi é configurada interativamente. Esta configuração é utilizada pelo módulo codex e também é aplicada a vários módulos de aplicativos de LLM, incluindo moonshot e claude.

```sh
x moonshot --cfg
```

Com um único comando, a chave de API do Kimi pode ser configurada diretamente. Essa configuração será então usada pelo módulo codex e também estendida a outros módulos de aplicativos de LLM, como moonshot e claude.

```sh
x moonshot --cfg apikey="<your api key>"
```

Iniciar o codex e conectar ao modelo kimi k2.

```sh
x codex kimi
```

## Uso

```sh
x codex kimi
```