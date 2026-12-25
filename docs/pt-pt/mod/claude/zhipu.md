---
url: /pt-pt/mod/claude/zhipu.md
---
# x claude zhipu

Iniciar o claude-code e conectar ao modelo zhipu.


::: tip
Usa `x zhipu --cfg apikey="<your api key>"` para configurares a tua chave de API, permitindo que o claude-code aceda corretamente ao modelo zhipu.
:::


## Exemplos

A chave de API do zhipu é configurada interativamente. Esta configuração será utilizada pelo módulo claude e aplicada simultaneamente a vários módulos de aplicações Large Language Model (LLM), incluindo zhipu e codex.

```sh
x zhipu init
```

Com um único comando, a chave de API da zhipu pode ser configurada diretamente. Esta configuração específica será depois usada pelo módulo claude e estendida a vários outros módulos de aplicações LLM, incluindo zhipu e codex.

```sh
x zhipu --cfg apikey="<your api key>"
```

Iniciar o claude-code e conectar ao modelo zhipu.

```sh
x claude zhipu
```

## Utilização

```sh
x claude zhipu
```