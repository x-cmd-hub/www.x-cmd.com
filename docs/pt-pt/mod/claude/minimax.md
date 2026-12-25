---
url: /pt-pt/mod/claude/minimax.md
---
# x claude minimax

Inicia o claude-code e conecta-te ao modelo MiniMax.


::: tip
Usa `x minimax --cfg apikey="<your api key>"` para configurares a tua chave de API, permitindo que o claude-code aceda corretamente ao modelo MiniMax.
:::


## Exemplos

A chave de API do MiniMax é configurada interativamente. Esta configuração será utilizada pelo módulo claude e aplicada simultaneamente a vários módulos de aplicações de Modelos de Linguagem Grandes (LLM), incluindo codex.

```sh
x minimax init
```

Com um único comando, a chave de API da MiniMax pode ser configurada diretamente. Esta configuração será usada pelo módulo claude e também estendida a vários outros módulos de aplicações LLM, incluindo codex.

```sh
x minimax --cfg codingplan_apikey="<your api key>"
```

Inicia o claude-code e conecta-te ao modelo MiniMax.

```sh
x claude mm
```

## Utilização

```sh
x claude minimax|mm
```