---
url: /pt-pt/mod/claude/kimi.md
---
# x claude kimi

Inicia o claude-code e conecta-te ao modelo de código do kimi.


::: tip
Usa `x kimi --cfg apikey="<your api key>"` para configurares a tua chave de API, permitindo que o claude-code aceda corretamente ao modelo de código kimi.
:::


## Exemplos

A chave de API do kimi é configurada interativamente. Esta configuração será utilizada pelo módulo claude e aplicada simultaneamente a vários módulos de aplicações de Modelos de Linguagem Grandes (LLM), incluindo moonshot e codex.

```sh
x kimi init
```

Com um único comando, a chave de API da Kimi pode ser configurada diretamente. Esta configuração será usada pelo módulo claude e também estendida a vários outros módulos de aplicações LLM, incluindo moonshot e codex.

```sh
x kimi --cfg apikey="<your api key>"
```

Inicia o claude-code e conecta-te ao modelo de código do kimi.

```sh
x claude kimi
```

## Utilização

```sh
x claude kimi
```