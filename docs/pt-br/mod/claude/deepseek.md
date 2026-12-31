---
url: /pt-br/mod/claude/deepseek.md
---
# x claude deepseek

Iniciar claude-code e conectar ao modelo DeepSeek.


::: tip
Use `x deepseek --cfg apikey="<your api key>"` para configurar sua chave de API, permitindo que o claude-code acesse corretamente o modelo DeepSeek.
:::


## Exemplo

A chave de API do deepseek é configurada interativamente. Esta configuração será utilizada pelo módulo claude e aplicada simultaneamente a vários módulos de aplicativos Large Language Model (LLM), incluindo deepseek e codex.

```sh
x deepseek init
```

Com um único comando, a chave de API da DeepSeek pode ser configurada diretamente. Essa configuração específica será então usada pelo módulo claude e será estendida a vários outros módulos de aplicação LLM, incluindo deepseek e codex.

```sh
x deepseek --cfg apikey="<your api key>"
```

Iniciar claude-code e conectar ao modelo DeepSeek.

```sh
x claude ds
```

## Uso

```sh
x claude deepseek|ds
```