---
url: /pt-pt/mod/claude/deepseek.md
---
# x claude deepseek

Iniciar o claude-code e conectar ao modelo DeepSeek.


::: tip
Usa `x deepseek --cfg apikey="<your api key>"` para configurares a tua chave de API, permitindo que o claude-code aceda corretamente ao modelo DeepSeek.
:::


## Exemplos

A chave de API do deepseek é configurada interativamente. Esta configuração será utilizada pelo módulo claude e aplicada simultaneamente a vários módulos de aplicações Large Language Model (LLM), incluindo deepseek e codex.

```sh
x deepseek init
```

Com um único comando, a chave de API da DeepSeek pode ser configurada diretamente. Esta configuração específica será depois usada pelo módulo claude e estendida a vários outros módulos de aplicações LLM, incluindo deepseek e codex.

```sh
x deepseek --cfg apikey="<your api key>"
```

Iniciar o claude-code e conectar ao modelo DeepSeek.

```sh
x claude ds
```

## Utilização

```sh
x claude deepseek|ds
```