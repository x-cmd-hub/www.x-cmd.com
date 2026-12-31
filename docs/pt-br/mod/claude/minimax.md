---
url: /pt-br/mod/claude/minimax.md
---
# x claude minimax

Inicie o claude-code e conecte-se ao modelo MiniMax.


::: tip
Use `x minimax --cfg apikey="<your api key>"` para configurar sua chave de API, permitindo que o claude-code acesse corretamente o modelo MiniMax.
:::


## Exemplo

A chave de API do MiniMax é configurada interativamente. Esta configuração será utilizada pelo módulo claude e aplicada simultaneamente a vários módulos de aplicativos de Modelos de Linguagem Grande (LLM), incluindo codex.

```sh
x minimax init
```

Com um único comando, a chave de API da MiniMax pode ser configurada diretamente. Essa configuração será usada pelo módulo claude e também estendida a vários outros módulos de aplicativos LLM, incluindo codex.

```sh
x minimax --cfg codingplan_apikey="<your api key>"
```

Inicie o claude-code e conecte-se ao modelo MiniMax.

```sh
x claude mm
```

## Uso

```sh
x claude minimax|mm
```