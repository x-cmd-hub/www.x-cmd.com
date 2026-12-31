---
url: /pt-br/mod/claude/kimi.md
---
# x claude kimi

Inicie o claude-code e conecte-se ao modelo de código do kimi.


::: tip
Use `x kimi --cfg apikey="<your api key>"` para configurar sua chave de API, permitindo que o claude-code acesse corretamente o modelo de código kimi.
:::


## Exemplo

A chave de API do kimi é configurada interativamente. Esta configuração será utilizada pelo módulo claude e aplicada simultaneamente a vários módulos de aplicativos de Modelos de Linguagem Grande (LLM), incluindo moonshot e codex.

```sh
x kimi init
```

Com um único comando, a chave de API da Kimi pode ser configurada diretamente. Essa configuração será usada pelo módulo claude e também estendida a vários outros módulos de aplicativos LLM, incluindo moonshot e codex.

```sh
x kimi --cfg apikey="<your api key>"
```

Inicie o claude-code e conecte-se ao modelo de código do kimi.

```sh
x claude kimi
```

## Uso

```sh
x claude kimi
```