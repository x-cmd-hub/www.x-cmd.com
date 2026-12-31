---
url: /pt-br/mod/claude/openrouter.md
---
# x claude openrouter

Iniciar o claude-code e acessar modelos de IA via OpenRouter


::: tip
Use `x openrouter --cfg apikey="<your api key>"` para configurar a chave de API, permitindo que o claude-code acesse modelos de IA pelo OpenRouter
:::


## Exemplo

Configure interativamente a chave de API do OpenRouter. Esta configuração será usada pelo módulo claude e compartilhada com outros módulos relacionados a LLM, como openrouter e codex

```sh
x openrouter init
```

Configure a api key do OpenRouter em um único comando. Esta configuração será usada pelo módulo claude e compartilhada com outros módulos relacionados a LLM, como openrouter e codex

```sh
x openrouter --cfg apikey="<your api key>"
```

Iniciar o claude-code com modelos de IA acessados via OpenRouter

```sh
x claude or
```

## Uso

```sh
x claude openrouter|or
```